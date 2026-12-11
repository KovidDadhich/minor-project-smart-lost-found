# FindIt AI: 15h 40m Execution Plan

**Ports:** frontend `5173`, backend `4000`, AI service `8000`. Node 20 LTS, Python 3.11. Commit after every task with `git commit -m "T2.3"`.

**Clock checkpoints.** End of Phase 1 is hour 3:40, Phase 2 is 7:40, Phase 3 is 13:00, Phase 4 is 15:40, which leaves 20 minutes under the 16h cap. If you are more than 30 minutes behind at any checkpoint, apply the Slip Valve (bottom of this file).

## 0. MVP Scope Cuts (read first)

| PRD item | Cut or substitute | Why |
|---|---|---|
| PostgreSQL + pgAdmin | **Prisma on SQLite** (`file:./dev.db`). Enums become validated strings. JSONB embeddings become TEXT holding a JSON string. The four tables stay identical. | Saves install and config time. Swapping back is a provider change plus one migration. |
| Prisma version | **Pin Prisma 6.x.** | Don't take a major client-setup change mid-project. |
| `bcrypt` | **`bcryptjs`** | Avoids Windows native-build failures. Same API. |
| Express→FastAPI image handoff | Express sends a **relative path under the shared `UPLOAD_DIR`**. FastAPI re-validates the path stays inside that directory. | Local-only MVP, with no multipart plumbing. |
| Status `MATCHED` | Kept in the enum but **never set**. Items stay `ACTIVE` until a claim is approved. | Setting it would remove items from the matching pool. |
| Page 2 User Dashboard + Page 6 My Reports/Claims | **Merged into one `/my` page**: 5-tile stat strip plus tabs (Reports / Claims). "Recent activity" is dropped from the dashboard. | One page instead of two. |
| Sidebar layout | Replaced by the Airbnb top nav. | Design override rule. |
| Free-text location | **Preset campus location list** served by `/api/meta`. | Makes location pills trivial and removes dirty data. |
| `PATCH /api/items/:id` full edit | Only `{status:"CLOSED"}` by the owner or admin. | Editing is PRD Phase 2. |
| Claims on LOST reports | Claims exist **only on FOUND items**. A finder viewing LOST matches gets "View report" only. | Matches PRD §8.3. |
| Claims table | Add nullable `lostItemId` (links the claimant's lost report) and `reviewNote` (rejection reason). | Lets "Returned" close both reports. |
| Admin "remove report" | Soft-remove: set `status = CLOSED`. | Reversible. |
| Private/authorized image URLs | `/uploads` served statically with UUID filenames. The report form warns against uploading photos showing ID numbers. | Public listings show photos anyway. Signed URLs are deferred. |
| Auth extras | JWT in localStorage, 7-day expiry. No refresh tokens, password reset or email verification. Admin is seeded, never self-registered. | MVP scope. |
| Postman and pgAdmin | `backend/requests.http` (VS Code REST Client) plus FastAPI `/docs`. | Faster. |
| Evaluation | 24 reports. Metrics are Top-1, Hit@3 (equals Recall@3 for single true matches) and MRR. | PRD allows MRR "if time permits". |
| Project report document | **Not in the 15h40m.** T4.2 and T4.6 produce its evidence (eval table, screenshots). | Writing it is separate work. |
| Rate limiting, HTTPS, audit logs, notifications, match feedback, auto-categorizing, deployment | Already PRD Phase 2/3. Untouched. | n/a |

## Shared shapes (used by every task below)

```json
// Error (all failures)
{ "error": { "code": "STRING_CODE", "message": "human text" } }

// PublicItem (what everyone sees)
{ "id": "uuid", "reportType": "LOST|FOUND", "itemName": "", "category": "", "description": "",
  "location": "", "itemDate": "YYYY-MM-DD", "imageUrl": "/uploads/found/x.jpg | null",
  "status": "ACTIVE|CLAIMED|RETURNED|CLOSED", "createdAt": "ISO", "isOwner": false, "ownerFirstName": "" }

// OwnerItem = PublicItem + (owner or admin only)
{ "privateDetails": "string | null", "embeddingStatus": "NONE|READY|FAILED" }

// MatchRow
{ "matchId": "uuid", "finalScore": 0.0, "textScore": 0.0, "imageScore": 0.0, "label": "HIGH|MODERATE|LOW",
  "canClaim": false, "other": "PublicItem" }
// imageScore is null when either report has no photo

// AI service (all calls need header X-Internal-Key; /ai/health exempt)
POST /ai/text-embedding   { "text": "..." }            -> { "embedding": [384 floats], "dim": 384 }
POST /ai/image-embedding  { "image_path": "found/uuid.jpg" } -> { "embedding": [512 floats], "dim": 512 }
POST /ai/match  { "query": { "text_embedding": [], "image_embedding": [] | null },
                  "candidates": [ { "id": "uuid", "text_embedding": [], "image_embedding": [] | null } ],
                  "top_k": 5 }
             -> { "results": [ { "id": "uuid", "text_score": 0.0, "image_score": 0.0 | null, "final_score": 0.0 } ] }
```

**Initial tunables (changed only in T4.3, from real results):** weights 0.60 text / 0.40 image, `IMG_FLOOR` 0.50, label thresholds HIGH ≥ 0.70 and MODERATE ≥ 0.45, `MATCH_MIN` 0.30.

---

## PHASE 1: Setup, Schema & AI Baseline (3h 40m)

### T1.1 · 20 min · Skeleton, git, env contracts
- **Files:** `FindItAI/{backend,frontend,ai-service,docs}/`, `.gitignore`, `README.md` (stub), `backend/.env.example`, `ai-service/.env.example`, `frontend/.env.example`, `docs/DESIGN.md`, `docs/ROADMAP.md`, `docs/FindIt_AI_PRD.md`, plus empty `backend/seed-data/images/`, `backend/scripts/`, `ai-service/scripts/`, `ai-service/eval/`
- **Action:**
  - [ ] Create the folders per PRD §7.3, and save Part 1 and Part 2 into `docs/`.
  - [ ] `git init`, then ignore `node_modules`, `.env`, `backend/uploads/*`, `*.db`, `__pycache__`, `.venv`, `dist`.
  - [ ] Backend env keys: `PORT=4000`, `DATABASE_URL`, `JWT_SECRET`, `JWT_EXPIRES_IN=7d`, `AI_SERVICE_URL`, `AI_INTERNAL_KEY`, `UPLOAD_DIR`, `FRONTEND_ORIGIN`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `DEMO_PASSWORD`.
  - [ ] AI env keys: `AI_INTERNAL_KEY`, `UPLOAD_DIR` (same absolute path as backend), `TEXT_WEIGHT`, `IMAGE_WEIGHT`, `IMG_FLOOR`, `MAX_IMAGE_MB=5`.
  - [ ] Frontend env key: `VITE_API_URL` (unused when the proxy is on, but keep the key).
- **Done Check:** `git check-ignore backend/.env` prints the path, and `git log` shows the first commit.

### T1.2 · 25 min · Python env and model warm-up
- **Files:** `ai-service/requirements.txt`, `ai-service/scripts/warmup_models.py`
- **Action:**
  - [ ] Create `ai-service/.venv`.
  - [ ] Install PyTorch first, using the Windows/pip/CUDA command from the pytorch.org selector. Then install `fastapi`, `uvicorn[standard]`, `sentence-transformers`, `transformers`, `pillow`, `numpy`, `scikit-learn` and `python-dotenv`, and run `pip freeze > requirements.txt`.
  - [ ] The warm-up script loads `all-MiniLM-L6-v2` and `clip-vit-base-patch32` and prints the device and both embedding dimensions.
  - [ ] **While the downloads run (parallel, not budgeted):** collect ~18 photos into `backend/seed-data/images/` (phone shots or free stock) for T4.1.
- **Done Check:** the script prints `cuda: True` (or `False` and CPU still works), `text dim 384` and `image dim 512`. A second run finishes in under 15s.

### T1.3 · 20 min · Express scaffold
- **Files:** `backend/package.json` (`"type":"module"`), `backend/server.js`, `backend/src/app.js`, `backend/src/config/env.js`, `backend/src/middleware/errorHandler.js`, `backend/src/utils/AppError.js`
- **Action:**
  - [ ] Install `express cors dotenv zod bcryptjs jsonwebtoken multer file-type helmet @prisma/client`. Dev: `prisma@6 nodemon`.
  - [ ] `env.js` validates all required keys at boot and exits with a readable message.
  - [ ] `app.js`: helmet, CORS limited to `FRONTEND_ORIGIN`, JSON body limit 1mb, `GET /api/health`, a 404 handler, and the central error handler that returns the Error shape with no stack trace.
  - [ ] `AppError(status, code, message)` helper.
- **Done Check:** `GET /api/health` returns `{"ok":true}`. Remove `JWT_SECRET` from `.env` and the server refuses to start with a clear message. Then restore it.

### T1.4 · 30 min · Prisma schema, migration, constants
- **Files:** `backend/prisma/schema.prisma`, `backend/src/config/prisma.js`, `backend/src/config/constants.js`
- **Action:**
  - [ ] SQLite datasource, with UUID string ids.
  - [ ] **User:** `name, email (unique), passwordHash, role="USER", createdAt, updatedAt`.
  - [ ] **Item:** `userId, reportType, itemName, category, description, location, itemDate, imagePath?, privateDetails?, textEmbedding? (JSON string), imageEmbedding? (JSON string), embeddingStatus="NONE", status="ACTIVE", timestamps`.
  - [ ] **Claim:** `itemId, claimantId, lostItemId?, claimDescription, verificationDetails, status="PENDING", reviewedById?, reviewedAt?, reviewNote?, timestamps`. Use **named relations**, because Claim links to Item twice and User twice.
  - [ ] **Match:** `lostItemId, foundItemId, textScore, imageScore?, finalScore, timestamps`, with `@@unique([lostItemId, foundItemId])`.
  - [ ] Indexes per PRD §8.6.
  - [ ] `constants.js` holds `CATEGORIES` (the PRD's 7), `LOCATIONS` (Main Library, Canteen, Hostel Block, Academic Block, Lab Complex, Sports Ground, Main Gate / Parking, Bus Stop, Other), status lists, `SCORE_LABELS {HIGH:0.70, MODERATE:0.45}` and `MATCH_MIN 0.30`.
  - [ ] Run `prisma migrate dev --name init`.
- **Done Check:** `npx prisma validate` passes, and `npx prisma studio` shows 4 empty tables.

### T1.5 · 15 min · Seed admin and demo users
- **Files:** `backend/prisma/seed.js`, `backend/package.json` (`prisma.seed` entry)
- **Action:**
  - [ ] Upsert an ADMIN from `ADMIN_EMAIL` and `ADMIN_PASSWORD`.
  - [ ] Upsert `alice@demo.test` and `bob@demo.test` as USER with `DEMO_PASSWORD`.
  - [ ] Hash with `bcryptjs`.
- **Done Check:** `npx prisma db seed`, run twice, creates no duplicates. Studio shows 3 users with hashes starting `$2` and one ADMIN.

### T1.6 · 25 min · FastAPI skeleton, model loader, health
- **Files:** `ai-service/app/main.py`, `app/config.py`, `app/model_loader.py`, `app/security.py`, `app/schemas.py`
- **Action:**
  - [ ] `config.py` reads the env keys from T1.1.
  - [ ] `model_loader.py` loads both models once at app startup (lifespan), chooses CUDA if available, and exposes cached `get_text_model()` and `get_clip()`.
  - [ ] `security.py` is a dependency that checks `X-Internal-Key` and returns 401 on mismatch. `/ai/health` is exempt.
  - [ ] `GET /ai/health` returns `{status, device, text_model, image_model}`.
  - [ ] Bind to `127.0.0.1`. Enable no CORS.
- **Done Check:** `uvicorn app.main:app --port 8000` starts and `/docs` loads. Health shows the correct device. The model-load log line appears once at startup and never per request.

### T1.7 · 25 min · Text embedding endpoint
- **Files:** `ai-service/app/text_embeddings.py`, `ai-service/scripts/sanity_text.py`, route in `main.py`
- **Action:**
  - [ ] `embed_text(text)` returns an L2-normalized 384-dim list.
  - [ ] `POST /ai/text-embedding` validates a 1–2000 character string.
  - [ ] The sanity script embeds the PRD's wallet/library pair plus two unrelated sentences and prints the cosine values.
- **Done Check:** in `/docs`, the response has `dim 384` and a vector norm of about 1.0. The wallet-pair cosine is clearly above both unrelated pairs. Note the numbers in `docs/eval_results.md` scratch.

### T1.8 · 30 min · Image embedding endpoint
- **Files:** `ai-service/app/image_embeddings.py`, `ai-service/scripts/sanity_image.py`, route in `main.py`
- **Action:**
  - [ ] `embed_image(relative_path)` resolves the path under `UPLOAD_DIR` and rejects `..`, absolute paths and symlink escapes with 403.
  - [ ] Verify the file with Pillow (jpeg/png/webp only, ≤ `MAX_IMAGE_MB`), convert to RGB, preprocess with CLIP's processor, call `get_image_features`, and L2-normalize to 512 dims.
  - [ ] `POST /ai/image-embedding`.
  - [ ] The sanity script compares two similar-object photos against one different object (point `UPLOAD_DIR` at a temp folder).
- **Done Check:** `{"image_path":"../x"}` returns 403. A valid path returns `dim 512`. The similar-pair cosine beats the different-object cosine. Note the raw values: CLIP image cosines run high even for unrelated photos, which is why `IMG_FLOOR` exists.

### T1.9 · 30 min · Similarity and match endpoint
- **Files:** `ai-service/app/similarity.py`, `ai-service/app/matching.py`, route `/ai/match` in `main.py`
- **Action:**
  - [ ] `cosine` is the dot product of normalized vectors.
  - [ ] `text_score = clip(cos, 0, 1)`.
  - [ ] `image_score = clip((cos − IMG_FLOOR) / (1 − IMG_FLOOR), 0, 1)`, and it is **null** unless both query and candidate have image embeddings (excluded, never zero).
  - [ ] `final = TEXT_WEIGHT·text + IMAGE_WEIGHT·image` if `image_score` is not null, else `final = text`.
  - [ ] Sort descending, apply `top_k`, and round to 4 decimals.
  - [ ] Validate dims 384/512 (422 on mismatch) and reject more than 200 candidates (413).
- **Done Check:** build a request from the sanity outputs (1 query, 3 candidates, one with a null image). Results come back sorted descending, and the null-image candidate has `final_score == text_score`. A wrong dimension returns 422.

---

## PHASE 2: Backend API & AI Endpoints (4h 00m)

### T2.1 · 30 min · Authentication
- **Files:** `backend/src/routes/auth.routes.js`, `controllers/auth.controller.js`, `middleware/auth.js`, `utils/validators.js`, `utils/jwt.js`, `backend/requests.http`
- **Action:**
  - [ ] `POST /api/auth/register` takes `{ name (2–100), email, password (≥8) }` and returns 201 `{ token, user:{id,name,email,role} }`. Lowercase the email, return 409 `EMAIL_TAKEN` on a duplicate, and always assign role `USER` (the body role is ignored).
  - [ ] `POST /api/auth/login` takes `{ email, password }` and returns the same shape. Unknown email and wrong password both return an identical 401 `INVALID_CREDENTIALS`.
  - [ ] `GET /api/auth/me` returns `{ user }`.
  - [ ] `requireAuth` verifies the Bearer JWT (payload `{sub, role}`) and re-loads the user from the DB on every request, returning 401 `TOKEN_INVALID` otherwise.
  - [ ] `requireAdmin` returns 403 `FORBIDDEN`.
  - [ ] Start `requests.http` here and add every request you run from now on.
- **Done Check:** register OK, duplicate returns 409, wrong password returns 401, `/me` without a token returns 401. A register body containing `"role":"ADMIN"` still yields `USER`.

### T2.2 · 20 min · Meta endpoint and AI client
- **Files:** `backend/src/routes/meta.routes.js`, `services/aiClient.js`, `backend/scripts/smoke-ai.js`
- **Action:**
  - [ ] `GET /api/meta` (public) returns `{ categories:[], locations:[] }`.
  - [ ] `aiClient.embedText(text)`, `embedImage(relPath)` and `matchScores(payload)` use native `fetch` with the `X-Internal-Key` header and a timeout (20s text/match, 30s image).
  - [ ] Any network failure or 5xx throws `AppError(503,"AI_UNAVAILABLE")`, and AI error bodies are never forwarded to clients.
- **Done Check:** the smoke script with the AI service up prints a 384-length embedding. With the AI service stopped it prints `AI_UNAVAILABLE` and exits cleanly.

### T2.3 · 30 min · Create item with upload
- **Files:** `backend/src/routes/items.routes.js`, `controllers/items.controller.js` (`createItem`), `middleware/upload.js`, `utils/imageValidation.js`, `utils/serializers.js`, `src/app.js` (mount `/uploads`)
- **Action:**
  - [ ] `POST /api/items` (requireAuth, multipart): fields `reportType, itemName (2–150), category (in list), description (10–1000), location (in list), itemDate (valid, not in the future), privateDetails? (≤500)`, file field `image` (optional).
  - [ ] Upload pipeline: multer memory storage with a 5MB limit, magic-byte check via `file-type` (jpeg/png/webp only), extension taken from the detected type, written to `UPLOAD_DIR/{lost|found}/{uuid}.{ext}`. The directory is created at boot.
  - [ ] Serve `UPLOAD_DIR` at `/uploads` with directory listing off.
  - [ ] `serializers.js` provides `toPublicItem` and `toOwnerItem` (per the shapes above).
  - [ ] Respond 201 `{ item: OwnerItem, matchCount: 0 }`.
- **Done Check:** multipart POST as alice creates a DB row and a file. A text file renamed `.jpg` returns 400 `INVALID_IMAGE`. A 6MB image returns 413 `FILE_TOO_LARGE`. A missing `itemName` returns 422 with field errors. A future date returns 422.

### T2.4 · 25 min · List, read and close items
- **Files:** `items.controller.js` (`listItems`, `listMine`, `getItem`, `patchItem`), `items.routes.js`
- **Action:**
  - [ ] `GET /api/items?type&category&location&q&page` is public to any logged-in user. It defaults to `status=ACTIVE`, page size 24, and `q` is a case-insensitive contains on name and description. Returns `{ items:[PublicItem], page, pageSize, total }`.
  - [ ] `GET /api/items/mine` returns `{ items:[OwnerItem] }`. Register it **before** `/:id`.
  - [ ] `GET /api/items/:id` returns OwnerItem for the owner or admin and PublicItem for everyone else. CLOSED items return 404 to non-owners.
  - [ ] `PATCH /api/items/:id` accepts only `{ status:"CLOSED" }` from the owner or admin, otherwise 403.
- **Done Check:** as bob, search the `GET /api/items` JSON for `privateDetails`, `userId` and `Embedding`. None appear. GET of alice's item as bob has no `privateDetails`. PATCH of alice's item as bob returns 403.

### T2.5 · 25 min · Embedding service
- **Files:** `backend/src/services/embeddingService.js`, hook in `createItem`
- **Action:**
  - [ ] `buildItemText(item)` returns `itemName + ". " + category + ". " + description`.
  - [ ] `ensureEmbeddings(itemId)` embeds the text, and embeds the image if `imagePath` exists. It stores `JSON.stringify` arrays and sets `embeddingStatus` to `READY` or `FAILED`. It catches `AI_UNAVAILABLE` and never throws.
  - [ ] Call it inside `createItem` after the insert and before responding.
- **Done Check:** creating a report with a photo gives a text vector of length 384, an image vector of length 512 and `READY` in Studio. With the AI service stopped, the report still returns 201 with `FAILED`.

### T2.6 · 30 min · Matching service
- **Files:** `backend/src/services/matchService.js`, `backend/src/utils/scoreLabel.js`, hook in `createItem`
- **Action:**
  - [ ] `runMatchingForItem(itemId)`: candidates are the opposite `reportType`, `status=ACTIVE`, **same category**, a different user, and non-null `textEmbedding`.
  - [ ] Parse the stored JSON, call `aiClient.matchScores` with `top_k:5`, and keep results with `final_score ≥ MATCH_MIN`.
  - [ ] **Upsert** `Match` rows with correct orientation, so `lostItemId` is always the LOST item. Return the rows.
  - [ ] `scoreLabel(final)` returns `HIGH`, `MODERATE` or `LOW` from the thresholds.
  - [ ] Call it after `ensureEmbeddings` in `createItem`, and return `matchCount` in the response.
- **Done Check:** alice LOST "Black leather wallet near library" plus bob FOUND "Dark black wallet close to the library" (both "Bags and Wallets") creates one Match row with `textScore > 0.5`. A FOUND "Blue water bottle" in the same category scores lower. A candidate in a different category is excluded. Creating the FOUND first and the LOST second gives the same pair.

### T2.7 · 25 min · Matches, rematch and dashboard
- **Files:** `items.controller.js` (`getMatches`, `rematch`), `controllers/dashboard.controller.js`, `routes/dashboard.routes.js`
- **Action:**
  - [ ] `GET /api/items/:id/matches` (owner or admin only) returns `{ item: OwnerItem, matches:[MatchRow] }` sorted by `finalScore` descending. Include only matches whose `other` item is `ACTIVE`.
  - [ ] `canClaim = other.reportType==="FOUND" && other.status==="ACTIVE" && other.userId !== viewer && no PENDING claim exists on other`.
  - [ ] `POST /api/items/:id/rematch` (owner or admin) re-runs `ensureEmbeddings` if status isn't `READY`, then `runMatchingForItem`, and returns `{ matchCount }`.
  - [ ] `GET /api/dashboard/summary` returns `{ totalReports, activeLost, activeFound, potentialMatches, pendingClaims, recent:[OwnerItem ×5] }`.
- **Done Check:** the matches list is sorted descending and `other` has no `privateDetails`. bob requesting alice's `/matches` returns 403. Rematch after restarting the AI service flips `FAILED` to `READY`. Dashboard numbers equal Studio counts.

### T2.8 · 25 min · Claims
- **Files:** `routes/claims.routes.js`, `controllers/claims.controller.js`
- **Action:**
  - [ ] `POST /api/claims` takes `{ itemId, lostItemId?, claimDescription (20–1000), verificationDetails (10–1000) }` and returns 201 `{ claim }`.
  - [ ] Rules: the item must be FOUND and ACTIVE (else 400). The claimant must not be the finder (403 `OWN_ITEM`). Only one PENDING claim per item (409 `CLAIM_EXISTS`). If `lostItemId` is given, it must be a LOST item owned by the claimant.
  - [ ] `GET /api/claims/my` returns `{ claims:[{ id, status, claimDescription, createdAt, reviewedAt, reviewNote, item: PublicItem }] }`.
- **Done Check:** claiming your own found item returns 403. A second claim on the same item returns 409. A claim on a LOST item returns 400. A valid claim appears in `/claims/my` as `PENDING`.

### T2.9 · 30 min · Admin endpoints
- **Files:** `routes/admin.routes.js` (all routes behind `requireAuth` + `requireAdmin`), `controllers/admin.controller.js`, `services/claimService.js`
- **Action:**
  - [ ] `GET /api/admin/stats` returns `{ users, lostReports, foundReports, pendingClaims }`.
  - [ ] `GET /api/admin/claims?status=PENDING` returns `{ claims:[{ id, status, claimDescription, verificationDetails, reviewNote, createdAt, claimant:{name,email}, item: OwnerItem (includes the finder's privateDetails), lostItem: PublicItem|null }] }`.
  - [ ] `PATCH /api/admin/claims/:id` takes `{ action:"APPROVE"|"REJECT"|"COMPLETE", note? }`. In one Prisma transaction:
    - APPROVE moves the claim `PENDING→APPROVED` and the item to `CLAIMED`, and sets `reviewedById` and `reviewedAt`.
    - REJECT moves the claim `PENDING→REJECTED` and requires `note`. The item stays `ACTIVE`.
    - COMPLETE moves the claim `APPROVED→COMPLETED`, the item to `RETURNED`, and the linked lost item to `RETURNED` if present.
    - Any other transition returns 409 `INVALID_TRANSITION`.
  - [ ] `GET /api/admin/items` returns all items in any status. `DELETE /api/admin/items/:id` sets the item to `CLOSED`.
- **Done Check:** bob calling any `/api/admin/*` route returns 403. As admin, APPROVE flips the item to `CLAIMED` in Studio. Calling APPROVE twice returns 409. REJECT without a note returns 422.

---

## PHASE 3: Frontend Views (5h 20m)

### T3.1 · 30 min · Vite, Tailwind, shadcn, tokens
- **Files:** `frontend/` scaffold, `vite.config.js`, `jsconfig.json`, `components.json`, `src/index.css`, `src/main.jsx`, `index.html`
- **Action:**
  - [ ] `npm create vite` (React, **JavaScript**).
  - [ ] Install Tailwind and shadcn by following the current shadcn Vite guide exactly (JS, CSS variables on). Don't mix Tailwind versions.
  - [ ] Add shadcn components: `button input textarea label select dialog sheet tabs table dropdown-menu sonner`.
  - [ ] Install `react-router-dom lucide-react @fontsource-variable/inter`.
  - [ ] Vite proxy `/api` and `/uploads` to `http://127.0.0.1:4000`.
  - [ ] In `index.css`, map every token from DESIGN.md §1–2 onto the shadcn CSS variables (background=canvas, foreground=ink, primary=`#FF385C`, border and input=hairline, ring=ink, base radius=8px). Add custom variables `--shadow-float`, the Lost/Found/score/status palettes, and breakpoints 744/1128/1440. Set body to Inter 16/1.5 ink on white.
- **Done Check:** `npm run dev` shows a white page in Inter. A temporary shadcn button shows computed background `rgb(255,56,92)` in DevTools. Remove it afterwards.

### T3.2 · 25 min · Token primitives and badges
- **Files:** `src/components/ui/button.jsx`, `input.jsx`, `textarea.jsx`, `select.jsx`, `src/components/TypeBadge.jsx`, `ScoreBadge.jsx`, `StatusChip.jsx`, `src/pages/Styleguide.jsx` (dev-only route `/styleguide`)
- **Action:**
  - [ ] Button variants `primary`, `secondary`, `tertiary`, `pill` and `icon-circle`, in sizes 48 and 40, with active, disabled and focus-visible states per DESIGN §3.
  - [ ] Input and textarea: 56px / 8px radius, 2px ink focus border, error state.
  - [ ] Select gets a pill variant.
  - [ ] `TypeBadge({type})`, `ScoreBadge({score,label})` (renders `87% · High similarity`) and `StatusChip({status})`.
  - [ ] The Styleguide page renders every variant and state.
- **Done Check:** `/styleguide` matches the DESIGN.md tables. Tab through the controls and the 2px ink outline is visible. The disabled primary button is pale pink.

### T3.3 · 30 min · API client, auth context, shell and routing
- **Files:** `src/services/api.js`, `src/services/endpoints.js`, `src/context/AuthContext.jsx`, `src/hooks/useMeta.js`, `src/components/ProtectedRoute.jsx`, `src/layouts/AppLayout.jsx`, `src/components/TopNav.jsx`, `src/utils/format.js`, `src/App.jsx`
- **Action:**
  - [ ] `api.js` is a fetch wrapper that attaches the Bearer token, handles JSON and multipart, and normalizes errors to `{code,message,status}`. On a 401 it clears the token and redirects to `/login`.
  - [ ] `endpoints.js` has one named function per API route.
  - [ ] `AuthContext` provides `user, loading, login, register, logout`. The token lives in localStorage under `findit_token`, and the user is restored via `/api/auth/me` on load.
  - [ ] `useMeta` fetches `/api/meta` once and caches it.
  - [ ] `ProtectedRoute({requireAdmin})` wraps routes.
  - [ ] `TopNav` per DESIGN: wordmark, tabs Browse / Report / My Activity (+ Admin for admins), account dropdown, and a mobile Sheet.
  - [ ] Routes: `/login`, `/browse` (default after login), `/report`, `/items/:id`, `/items/:id/matches`, `/my`, `/admin`. Mount the sonner `Toaster` in the layout.
- **Done Check:** log in via a temporary form and refresh, and the session persists. A USER visiting `/admin` is redirected to `/browse`. Logging out clears the token.

### T3.4 · 20 min · Landing / login / register
- **Files:** `src/pages/Auth.jsx`
- **Action:**
  - [ ] A centered 480px-max panel (white, 1px hairline, 14px radius, 24px padding) with the wordmark, a one-line product description, and Login/Register tabs.
  - [ ] Fields: name (register only), email, password. Inline errors in `#C13515`, with a full-width primary submit.
  - [ ] Below the panel, a three-item "How it works" row with Lucide icons: Report → AI finds matches → Admin-verified handover.
- **Done Check:** registering a new user lands on `/browse`. A wrong password shows an inline error with no crash. Layout is clean at 390px.

### T3.5 · 30 min · Item card and Browse feed
- **Files:** `src/components/ItemCard.jsx`, `ItemGrid.jsx`, `EmptyState.jsx`, `src/hooks/useItems.js`, `src/pages/Browse.jsx`
- **Action:**
  - [ ] `ItemCard({item, scoreBadge?})` per DESIGN §3 (1:1 photo, 14px radius, badge top-left, three meta lines, no-photo fallback with a category icon map, hover shadow only). The whole card links to `/items/:id`.
  - [ ] `ItemGrid` is 1/2/4 columns with a 16px gap and skeleton blocks while loading.
  - [ ] `useItems(params)` calls `GET /api/items`.
  - [ ] `EmptyState({message, action})` is one ink line plus one button.
  - [ ] `Browse.jsx` renders the grid with page-title 28/700 and pagination via "Load more" (tertiary).
- **Done Check:** after logging in as alice, seed cards render. Hovering shows the shadow and nothing scales. A no-photo item shows the grey placeholder with an icon. Network tab: no `privateDetails` in the response.

### T3.6 · 25 min · Filters and search pill
- **Files:** `src/components/FilterBar.jsx`, `SearchPill.jsx`, `Pill.jsx`, `Browse.jsx` (wire-up)
- **Action:**
  - [ ] Pill row 1: type segmented pills All/Lost/Found. Row 2: category pills (All + 7) with horizontal scroll. Plus a pill-style location select and the keyword `SearchPill` with the Rausch orb.
  - [ ] Filter state lives in URL search params (`type, category, location, q`), with a 300ms debounce on `q`.
  - [ ] "Clear filters" tertiary button appears when any filter is set.
- **Done Check:** clicking "Electronics" changes the URL to `?category=Electronics` and refetches. A reload preserves the filters. A no-result combination shows the empty state with "Clear filters".

### T3.7 · 30 min · Report Lost / Found form
- **Files:** `src/pages/Report.jsx`, `src/components/ReportForm.jsx`, `src/components/ImageDropzone.jsx`
- **Action:**
  - [ ] Two tabs, "Report lost item" and "Report found item", driven by `?type=`. Each shows its `TypeBadge` and different helper copy. The found tab asks the finder to record a distinctive detail in the private field.
  - [ ] Fields: item name, category, description, location, date, optional private details (Lock icon plus "Only visible to you and admins"), and the dropzone.
  - [ ] A static helper line: "Don't put phone numbers or full ID numbers in the description, and don't upload photos showing ID numbers."
  - [ ] `ImageDropzone` implements all five states from DESIGN §3, validates type and 5MB client-side, and fires no request on error.
  - [ ] Submit sends multipart via `endpoints.createItem`. During submit the button is disabled with "Finding matches…". On success, navigate to `/items/:id/matches?new=1`.
- **Done Check:** submit a lost report with a photo, and you land on the matches route with the row in Studio. An 8MB file shows the dropzone error and no network request fires. Server 422 errors show under the correct fields.

### T3.8 · 30 min · Item detail and claim
- **Files:** `src/pages/ItemDetail.jsx`, `src/components/ClaimCard.jsx`, `ClaimDialog.jsx`
- **Action:**
  - [ ] Layout per DESIGN: a 4:3 photo (14px radius), name at 22/500, `TypeBadge` and `StatusChip`, then detail rows (category, location, date, description) separated by hairlines.
  - [ ] Owner or admin sees a private-details block with the Lock label.
  - [ ] Sticky right-rail `ClaimCard`: for a non-owner viewing an ACTIVE FOUND item, a "Is this yours?" prompt with a primary "Submit claim" button. For an owner, a secondary "View AI matches" plus tertiary "Close report". For a LOST item viewed by someone else, a link to `/report?type=FOUND`. If a pending claim exists, show disabled "Claim pending". Below 744px it becomes a sticky bottom bar.
  - [ ] `ClaimDialog` (20px radius) with fields claim description and verification details ("Details only the owner would know"), a Lock label, and "An admin reviews every claim. Similarity scores never approve a handover."
- **Done Check:** as bob, claim alice's found item and see a toast and the "Claim pending" state. The own-item view shows no claim button. A duplicate claim surfaces the 409 message inline.

### T3.9 · 25 min · AI Match Results page
- **Files:** `src/pages/Matches.jsx`, `src/components/MatchCard.jsx`, `src/components/SourceItemBar.jsx`
- **Action:**
  - [ ] Fetch `GET /api/items/:id/matches`.
  - [ ] Header "Potential matches for {itemName}" with the `SourceItemBar` (small thumbnail, name, `TypeBadge`).
  - [ ] When `?new=1`, show a one-line banner "Report saved. Here's what we found."
  - [ ] Grid of `MatchCard`, built on `ItemCard` with a `ScoreBadge` top-right, sorted by score. Clicking opens the drawer (T3.10). A one-line muted note under the header: "Similarity is a ranking signal, not proof of ownership."
  - [ ] Empty state: "No close matches yet. We check again whenever a new report comes in."
  - [ ] Tertiary "Re-run matching" calls `POST /api/items/:id/rematch`, then refetches.
  - [ ] If `embeddingStatus === "FAILED"`, show the AI-offline banner.
- **Done Check:** with the seeded wallet pair, one card shows a percentage and a label. With zero matches the empty state renders. "Re-run" updates the list.

### T3.10 · 30 min · Match drawer (all states)
- **Files:** `src/components/MatchDrawer.jsx`, `ScoreBar.jsx`, `ClaimForm.jsx` (shared with `ClaimDialog`), `Matches.jsx` (wire-up)
- **Action:**
  - [ ] shadcn Sheet right-anchored, 480px (full-screen below 744px), per DESIGN §3 order: score block, two photos, score rows with `ScoreBar` (image row shows "Not compared · no photo" when null), detail rows.
  - [ ] Implement the footer states: claim CTA when `canClaim`, "View full report" otherwise, "Claim pending", and the inline claim-form view (Send claim / Back).
  - [ ] Implement the loading, error (with "Try again") and AI-offline banner states.
  - [ ] Esc and scrim click close it, and focus returns to the clicked card.
- **Done Check:** open a pair that has photos and see both score rows. Open a no-photo pair and see the "No photo" row, never 0%. The claim flow works from inside the drawer. Esc closes it.

### T3.11 · 20 min · My Activity
- **Files:** `src/pages/MyActivity.jsx`, `src/components/StatTile.jsx`, `ReportRow.jsx`, `ClaimRow.jsx`
- **Action:**
  - [ ] Five `StatTile`s from `/api/dashboard/summary`: Total reports, Active lost, Active found, Potential matches, Pending claims. Tiles are 14px-radius panels with a 28/700 number and a muted label.
  - [ ] Tabs: **My reports** (from `/api/items/mine`: thumbnail, name, `TypeBadge`, `StatusChip`, "View matches" link, "Close" action) and **My claims** (from `/api/claims/my`: item, `StatusChip`, submitted date, `reviewNote` if rejected).
- **Done Check:** the tile numbers equal Studio. After an admin approves in T3.12, a reload shows the claim as Approved.

### T3.12 · 25 min · Admin dashboard
- **Files:** `src/pages/Admin.jsx`, `src/components/admin/ClaimReviewDialog.jsx`, `src/components/admin/ReportsTable.jsx`
- **Action:**
  - [ ] Four `StatTile`s from `/api/admin/stats`.
  - [ ] Tabs: **Pending claims** (table: item, claimant, date, status, "Review" button) and **All reports** (table with a "Remove" button that opens a confirm dialog).
  - [ ] `ClaimReviewDialog` shows the item photo, the finder's private details and the claimant's verification text side by side, each with the Lock label. Actions: primary "Approve", secondary "Reject" (note required), and "Mark returned" when the claim is APPROVED.
  - [ ] Tables scroll horizontally on narrow screens.
- **Done Check:** approve a claim, and the row leaves Pending and the item disappears from Browse (no longer ACTIVE). Reject without a note is blocked. Remove closes the report.

---

## PHASE 4: Integration, Edge Cases & Demo/Viva Buffer (2h 40m)

### T4.1 · 25 min · Demo dataset
- **Files:** `backend/seed-data/items.json`, `backend/seed-data/ground_truth.json`, `backend/prisma/seed-demo.js`, `backend/package.json` (script `seed:demo`), `backend/seed-data/images/*`
- **Action:**
  - [ ] 24 reports = 10 LOST/FOUND pairs + 4 distractors. Photo coverage: 5 pairs with both photos, 2 pairs with one photo, 3 pairs text-only. Every pair uses different wording on each side.
  - [ ] Include ≥2 distractors in the same category with a different object (with photos), and 1 pair with similar text but a different category (documents a known limitation).
  - [ ] LOST reports belong to alice and FOUND to bob. `ground_truth.json` maps lost key to found key.
  - [ ] The seed script clears Item/Match/Claim (not users), copies images into `UPLOAD_DIR`, and goes through the **same code path as the API** (create item, `ensureEmbeddings`, `runMatchingForItem`).
  - [ ] Keep the two demo-wallet photos **out** of the seed for the live demo.
- **Done Check:** `npm run seed:demo` prints `24 items, 24 READY, N matches`, and Browse shows 24 cards.

### T4.2 · 30 min · Evaluation
- **Files:** `backend/scripts/export-eval.js`, `ai-service/eval/evaluate.py`, `docs/eval_results.md`
- **Action:**
  - [ ] The export script writes `ai-service/eval/data.json` with `{ items:[{key,type,category,text_embedding,image_embedding}], pairs:[[lostKey,foundKey]] }`.
  - [ ] `evaluate.py` reuses `app/similarity.py`. For each LOST item with a true partner, rank all FOUND items in the **same category** (as production does) under three scorers: text-only, image-only (items without images excluded, report n), and combined.
  - [ ] Compute Top-1, Hit@3 (= Recall@3 for one true match) and MRR. Write the table to `docs/eval_results.md` with n, date and config.
  - [ ] Record only real output. If combined isn't better than text-only, record that too.
- **Done Check:** a 3-method × 3-metric table prints and `eval_results.md` is saved.

### T4.3 · 15 min · Tune and lock config
- **Files:** `ai-service/.env`, `backend/src/config/constants.js`, `docs/eval_results.md` (append "Tuning log")
- **Action:**
  - [ ] Change one knob at a time in this order: `IMG_FLOOR`, then weights, then label thresholds, then `MATCH_MIN`. Re-run T4.2 after each change.
  - [ ] Stop when Top-1 stops improving or at 15 minutes.
  - [ ] Log the final config and add the note: "tuned on the same 24-report set, so results are optimistic."
  - [ ] Re-run `seed:demo`.
- **Done Check:** the true pairs show HIGH or MODERATE and the distractors show LOW or are absent on the Matches page. The final config is in `eval_results.md`.

### T4.4 · 25 min · Security and edge-case sweep
- **Files:** `docs/TEST_CHECKLIST.md`
- **Action:** run and tick each item:
  - [ ] Invalid login gives a generic error.
  - [ ] Register with `role:"ADMIN"` yields USER.
  - [ ] USER gets 403 on 3 admin endpoints.
  - [ ] bob gets 403 on alice's `/matches` and on PATCH of alice's item.
  - [ ] Public list and detail JSON contain no `privateDetails`, `userId` or embeddings.
  - [ ] Claim on own item gives 403, a double claim gives 409, and a claim on a LOST item gives 400.
  - [ ] Upload rejects a renamed `.txt`, a 6MB file and a `.gif`.
  - [ ] AI `image_path` traversal gives 403, and a call without the key gives 401.
  - [ ] A no-photo report is matched on text only and the UI shows "No photo".
  - [ ] AI service stopped: submit still succeeds, the banner shows, and Re-run works after restart.
  - [ ] A garbage or expired token redirects to `/login`.
  - [ ] Approve gives CLAIMED and Complete gives RETURNED, both visible in alice's My Activity.
  - [ ] Empty states: no search results, no matches, no claims.
- **Done Check:** every box is ticked, or the defect is fixed and re-tested. Commit.

### T4.5 · 20 min · Responsive and anti-slop polish
- **Files:** any under `frontend/src`
- **Action:**
  - [ ] Check Browse, Report, Detail, Matches (drawer full-screen), My Activity and Admin at 390, 820 and 1280px.
  - [ ] Audit against the 4 guardrails: search the source for `#FF385C` and the primary variant (only CTA, orb, wordmark), remove stray shadows, gradients and emoji, and confirm the score disclaimer appears everywhere a score does.
  - [ ] Delete the `/styleguide` route.
- **Done Check:** no horizontal page scroll at any of the 3 widths, and Rausch is only on CTA, orb and wordmark.

### T4.6 · 20 min · README, one-command start, screenshots
- **Files:** `README.md`, root `package.json` (script `dev` via `concurrently` for the 3 servers), `docs/screenshots/*.png`
- **Action:**
  - [ ] README sections: prerequisites, setup per service, env table, seed commands, demo accounts, port map, the architecture flow from PRD §7.2, and the project structure.
  - [ ] Take 7 screenshots: login, browse, report, detail, matches with drawer open, my activity, admin.
- **Done Check:** from fresh terminals, `npm run dev` brings up all three services, and the README steps work as written.

### T4.7 · 25 min · Demo rehearsal and viva sheet (buffer)
- **Files:** `docs/DEMO_SCRIPT.md`, `docs/VIVA_NOTES.md`
- **Action:**
  - [ ] `DEMO_SCRIPT.md` follows PRD §13's 10 steps with exact accounts, exact text to type, the two demo-wallet photos, and the expected score range. Add a fallback: if the AI service fails live, show the seeded matches and the eval table.
  - [ ] Rehearse twice with a timer (target ≤ 6 min), without opening Studio or Postman.
  - [ ] `VIVA_NOTES.md`: write a one-line answer, in your own words, for each of these:
    1. Why MiniLM and CLIP.
    2. What an embedding is, and why normalize.
    3. Why cosine similarity.
    4. Why 0.6/0.4 weights and what `IMG_FLOOR` does.
    5. Why a missing image is excluded rather than scored 0.
    6. Why the category filter is hard.
    7. Why admins approve claims, not the AI.
    8. How private fields stay private.
    9. What your eval numbers are and their limits.
    10. What breaks first at scale, and the pgvector fix.
- **Done Check:** two timed run-throughs complete cleanly, and all 10 answers are written.

---

## Slip Valve (apply in this order if you're behind at a checkpoint)

1. T4.5: cut to 10 min (mobile check on Browse and the drawer only).
2. T3.11: reduce the stat strip to 3 tiles (Total, Potential matches, Pending claims).
3. T3.6: drop the location pill and keep type, category and keyword.
4. T3.12: drop the "All reports" tab and keep Pending claims only.
5. T4.2: evaluate text-only vs combined only, and skip the image-only scorer.

**Never cut:** T2.4's privacy checks, T2.9's backend admin enforcement, the T3.10 no-photo state, and T4.7's rehearsal.