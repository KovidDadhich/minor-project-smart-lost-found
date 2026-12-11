# SECTION 1: Folder & File Tree

Scope: Express backend + FastAPI AI service. `frontend/` is excluded.

```
FindItAI/
├── .gitignore                      # Ignore secrets, db, uploads, venv
├── README.md                       # Setup, ports, accounts, demo steps
├── package.json                    # Root scripts running both services
├── docs/
│   ├── eval_results.md             # Evaluation table and tuning log
│   └── TEST_CHECKLIST.md           # Security and edge-case checklist
├── backend/
│   ├── package.json                # Deps, scripts, prisma seed hook
│   ├── server.js                   # Boots HTTP server, creates uploads
│   ├── .env.example                # Backend environment variable contract keys
│   ├── requests.http               # Manual REST Client request collection
│   ├── prisma/
│   │   ├── schema.prisma           # Four-model SQLite schema definition
│   │   ├── seed.js                 # Idempotent admin and demo users
│   │   ├── seed-demo.js            # Seeds 24 reports through pipeline
│   │   └── migrations/             # Generated Prisma migration SQL files
│   ├── src/
│   │   ├── app.js                  # Express app, middleware, route mounting
│   │   ├── config/
│   │   │   ├── env.js              # Validates env, exits on missing
│   │   │   ├── prisma.js           # Singleton PrismaClient export
│   │   │   └── constants.js        # Categories, locations, thresholds, enums
│   │   ├── middleware/
│   │   │   ├── auth.js             # requireAuth, requireAdmin guards
│   │   │   ├── upload.js           # Multer memory storage, 5MB
│   │   │   ├── validate.js         # Zod schema validation wrapper
│   │   │   └── errorHandler.js     # Central error and 404 handlers
│   │   ├── utils/
│   │   │   ├── AppError.js         # status, code, message error
│   │   │   ├── asyncHandler.js     # Forwards async errors to handler
│   │   │   ├── jwt.js              # Sign and verify tokens
│   │   │   ├── validators.js       # Zod schemas for all inputs
│   │   │   ├── imageValidation.js  # Magic-byte check, safe write
│   │   │   ├── serializers.js      # toPublicItem, toOwnerItem, toClaim
│   │   │   └── scoreLabel.js       # Score to HIGH/MODERATE/LOW
│   │   ├── services/
│   │   │   ├── aiClient.js         # Fetch wrapper for AI service
│   │   │   ├── embeddingService.js # Builds text, stores embeddings
│   │   │   ├── matchService.js     # Candidate selection, score upsert
│   │   │   └── claimService.js     # Claim state-transition transactions
│   │   ├── routes/
│   │   │   ├── auth.routes.js      # /api/auth route table
│   │   │   ├── meta.routes.js      # /api/meta route table
│   │   │   ├── items.routes.js     # /api/items route table
│   │   │   ├── claims.routes.js    # /api/claims route table
│   │   │   ├── dashboard.routes.js # /api/dashboard route table
│   │   │   └── admin.routes.js     # /api/admin guarded route table
│   │   └── controllers/
│   │       ├── auth.controller.js      # Register, login, me handlers
│   │       ├── items.controller.js     # Item CRUD, matches, rematch
│   │       ├── claims.controller.js    # Create and list claims
│   │       ├── dashboard.controller.js # Per-user summary counts
│   │       └── admin.controller.js     # Stats, claims, item moderation
│   ├── scripts/
│   │   ├── smoke-ai.js             # AI connectivity smoke test
│   │   ├── token.js                # Prints JWT for given email
│   │   ├── inspect-item.js         # Prints item embedding status/lengths
│   │   └── export-eval.js          # Dumps embeddings to eval JSON
│   ├── tests/                      # node:test; run against dev DB
│   │   ├── _helpers.js             # Start app, login, wipe items
│   │   ├── auth.test.js            # Auth contract assertions
│   │   ├── items.test.js           # Upload, list, privacy assertions
│   │   ├── matching.test.js        # Pairing, orientation, category assertions
│   │   ├── claims.test.js          # Claim rules assertions
│   │   ├── admin.test.js           # Admin transitions, 403 assertions
│   │   ├── ai-down.test.js         # Dead AI URL degradation
│   │   └── security.test.js        # Sweep from TEST_CHECKLIST
│   ├── seed-data/
│   │   ├── items.json              # 24 demo report definitions
│   │   ├── ground_truth.json       # lostKey to foundKey pairs
│   │   └── images/                 # Demo photos, user-supplied
│   └── uploads/                    # UPLOAD_DIR; lost/ and found/
└── ai-service/
    ├── requirements.txt            # Pinned Python dependencies
    ├── .env.example                # AI service env contract
    ├── app/
    │   ├── __init__.py             # Package marker
    │   ├── main.py                 # FastAPI app, routes, lifespan
    │   ├── config.py               # Typed env settings loader
    │   ├── model_loader.py         # Loads MiniLM and CLIP once
    │   ├── security.py             # X-Internal-Key dependency check
    │   ├── errors.py               # Error-shape exception handlers
    │   ├── schemas.py              # Pydantic request/response models
    │   ├── text_embeddings.py      # embed_text normalized 384-dim
    │   ├── image_embeddings.py     # Path guard, CLIP 512-dim
    │   ├── similarity.py           # Cosine, text/image score math
    │   └── matching.py             # Ranks candidates, final score
    ├── scripts/
    │   ├── warmup_models.py        # Downloads models, prints dims
    │   ├── sanity_text.py          # Prints text cosine sanity
    │   ├── sanity_image.py         # Image embedding self-check, PASS/FAIL
    │   └── make_fixture_images.py  # Generates synthetic test JPEGs
    ├── eval/
    │   ├── evaluate.py             # Top-1, Hit@3, MRR evaluation
    │   └── data.json               # Exported eval embeddings (generated)
    └── tests/
        ├── test_similarity.py      # Score math unit tests
        ├── test_match_api.py       # /ai/match contract tests
        └── test_path_guard.py      # Traversal and auth tests
```

---

# SECTION 2: Environment & Dependencies

## ai-service/requirements.txt
```
--extra-index-url https://download.pytorch.org/whl/cpu
torch==2.5.1
sentence-transformers==3.3.1
transformers==4.46.3
huggingface-hub==0.26.5
fastapi==0.115.6
uvicorn[standard]==0.34.0
pydantic==2.10.4
pillow==11.0.0
numpy==1.26.4
python-dotenv==1.0.1
pytest==8.3.4
httpx==0.28.1
```
- Python 3.11, `.venv` in `ai-service/`. The CPU wheel keeps the install small. CUDA is optional; to use it, replace the first line with the pytorch.org CUDA index.
- `scikit-learn` is omitted because cosine is plain numpy.
- `python-multipart` is not needed because the AI service uses JSON only.

## backend/package.json
```
"type":"module", "engines":{"node":">=20"}
scripts: dev="nodemon server.js", start="node server.js",
         seed="prisma db seed", seed:demo="node prisma/seed-demo.js",
         export:eval="node scripts/export-eval.js", test="node --test tests/"
prisma: {"seed":"node prisma/seed.js"}
dependencies:
  express 4.21.2 | cors 2.8.5 | helmet 8.0.0 | dotenv 16.4.7 | zod 3.24.1
  bcryptjs 2.4.3 | jsonwebtoken 9.0.2 | multer 2.0.2 | file-type 19.6.0
  @prisma/client 6.2.1
devDependencies: prisma 6.2.1 | nodemon 3.1.9
```
- No uuid package: use `crypto.randomUUID()`.
- No axios: use native `fetch` + `AbortController`.

## Root package.json
```
scripts: dev:backend="npm --prefix backend run dev"
         dev:ai="cd ai-service && python -m uvicorn app.main:app --host 127.0.0.1 --port 8000"
         dev="concurrently -n api,ai \"npm run dev:backend\" \"npm run dev:ai\""
devDependencies: concurrently 9.1.2
```
`dev:ai` assumes the venv is activated.

## backend/.env.example
```
PORT=4000
NODE_ENV=development
DATABASE_URL="file:./dev.db"            # relative to prisma/ → prisma/dev.db
JWT_SECRET=replace-with-32+-char-random-string-xxxxxxxx
JWT_EXPIRES_IN=7d
AI_SERVICE_URL=http://127.0.0.1:8000
AI_INTERNAL_KEY=dev-internal-key-123
UPLOAD_DIR=/abs/path/FindItAI/backend/uploads     # ABSOLUTE; identical in ai-service/.env
FRONTEND_ORIGIN=http://localhost:5173
ADMIN_EMAIL=admin@findit.test
ADMIN_PASSWORD=AdminPass123!
DEMO_PASSWORD=DemoPass123!
```
`env.js` rules:
- All keys are required.
- `JWT_SECRET` must be at least 32 characters.
- `UPLOAD_DIR` must pass `path.isAbsolute`.
- `PORT` must be an integer.
- On failure, print the missing/invalid keys and `process.exit(1)`.

## ai-service/.env.example
```
HOST=127.0.0.1
PORT=8000
AI_INTERNAL_KEY=dev-internal-key-123
UPLOAD_DIR=/abs/path/FindItAI/backend/uploads
TEXT_MODEL=sentence-transformers/all-MiniLM-L6-v2
IMAGE_MODEL=openai/clip-vit-base-patch32
TEXT_WEIGHT=0.60
IMAGE_WEIGHT=0.40
IMG_FLOOR=0.50
MAX_IMAGE_MB=5
MAX_CANDIDATES=200
```
Frontend key `VITE_API_URL` belongs to `frontend/.env.example` and is out of scope.

---

# SECTION 3: Database Schema & Storage

**Engine:** SQLite via Prisma 6 (`provider="sqlite"`). Ids are `String @id @default(uuid())`. Enums are validated strings, because SQLite has no enums. Timestamps are `DateTime`. Embeddings are `String` (TEXT) holding a JSON array.

**User** (table `User`)

| Column | Type | Constraints |
|---|---|---|
| id | String | PK |
| name | String | |
| email | String | UNIQUE, stored lowercase |
| passwordHash | String | bcryptjs, cost 10 |
| role | String | default "USER"; USER\|ADMIN |
| createdAt | DateTime | default now() |
| updatedAt | DateTime | @updatedAt |

**Item** (table `Item`)

| Column | Type | Constraints |
|---|---|---|
| id | String | PK |
| userId | String | FK→User.id, onDelete Restrict |
| reportType | String | LOST\|FOUND |
| itemName | String | 2–150 chars |
| category | String | in CATEGORIES |
| description | String | 10–1000 chars |
| location | String | in LOCATIONS |
| itemDate | DateTime | not in the future |
| imagePath | String? | relative, e.g. `found/<uuid>.jpg` |
| privateDetails | String? | ≤500 chars; never public |
| textEmbedding | String? | JSON float[384] |
| imageEmbedding | String? | JSON float[512] |
| embeddingStatus | String | default "NONE"; NONE\|READY\|FAILED |
| status | String | default "ACTIVE"; ACTIVE\|MATCHED\|CLAIMED\|RETURNED\|CLOSED |
| createdAt | DateTime | default now() |
| updatedAt | DateTime | @updatedAt |

Indexes:
- `@@index([userId])`
- `@@index([reportType,status,category])`
- `@@index([status,createdAt])`
- `@@index([embeddingStatus])`

`MATCHED` stays in the enum but is never set.

**Claim** (table `Claim`)

| Column | Type | Constraints |
|---|---|---|
| id | String | PK |
| itemId | String | FK→Item.id, relation "ClaimItem" |
| claimantId | String | FK→User.id, relation "ClaimClaimant" |
| lostItemId | String? | FK→Item.id, relation "ClaimLostItem" |
| claimDescription | String | 20–1000 chars |
| verificationDetails | String | 10–1000 chars |
| status | String | default "PENDING"; PENDING\|APPROVED\|REJECTED\|COMPLETED |
| reviewedById | String? | FK→User.id, relation "ClaimReviewer" |
| reviewedAt | DateTime? | |
| reviewNote | String? | required on REJECT |
| createdAt | DateTime | default now() |
| updatedAt | DateTime | @updatedAt |

Indexes:
- `@@index([itemId,status])`
- `@@index([claimantId])`
- `@@index([status,createdAt])`

Because Claim links to Item twice and User twice, each relation needs an explicit name and a back-relation field on Item and User.

**Match** (table `Match`)

| Column | Type | Constraints |
|---|---|---|
| id | String | PK |
| lostItemId | String | FK→Item.id, relation "MatchLost", onDelete Cascade |
| foundItemId | String | FK→Item.id, relation "MatchFound", onDelete Cascade |
| textScore | Float | 0–1 |
| imageScore | Float? | null if either report has no photo |
| finalScore | Float | 0–1 |
| createdAt | DateTime | default now() |
| updatedAt | DateTime | @updatedAt |

Constraints and indexes:
- `@@unique([lostItemId,foundItemId])`
- `@@index([foundItemId])`
- `@@index([lostItemId,finalScore])`

**State machines**
- Claim: `PENDING→APPROVED|REJECTED`, `APPROVED→COMPLETED`. Any other transition returns 409 INVALID_TRANSITION.
- Item: `ACTIVE→CLAIMED` (on APPROVE), `CLAIMED→RETURNED` (on COMPLETE; the linked lost item also becomes RETURNED), `any→CLOSED` (owner or admin PATCH, or admin DELETE).

**constants.js**
```
CATEGORIES (7, assumed — PRD not supplied; edit if PRD differs):
  ["Bags and Wallets","Electronics","Documents and Cards","Keys",
   "Clothing and Accessories","Books and Stationery","Other"]
LOCATIONS: ["Main Library","Canteen","Hostel Block","Academic Block","Lab Complex",
            "Sports Ground","Main Gate / Parking","Bus Stop","Other"]
SCORE_LABELS={HIGH:0.70,MODERATE:0.45}; MATCH_MIN=0.30; PAGE_SIZE=24
```

**Image storage**
- Local disk only, rooted at the absolute `UPLOAD_DIR`: `UPLOAD_DIR/lost/<uuid>.<jpg|png|webp>` and `UPLOAD_DIR/found/<uuid>.<ext>`.
- Subfolder = lowercase reportType. Extension comes from the magic-byte-detected type, never from the client filename.
- `Item.imagePath` stores the relative path (`found/<uuid>.jpg`). `imageUrl` = `"/uploads/" + imagePath`.
- Created at boot with `fs.mkdirSync(recursive)`.
- Express serves it via `express.static(UPLOAD_DIR,{index:false,dotfiles:"deny"})` at `/uploads`. Helmet is set to `crossOriginResourcePolicy:"cross-origin"`.
- The AI service reads the same directory by relative path only.
- If the DB insert fails after the file write, unlink the file.

---

# SECTION 4: AI/ML Engine & API Blueprint

## 4A. ML Pipeline

**P0 Models** (loaded once in FastAPI `lifespan`; log one line at startup; device = cuda if available, else cpu; run under `torch.inference_mode()`)
- Text: `sentence-transformers/all-MiniLM-L6-v2` → 384-d.
- Image: `openai/clip-vit-base-patch32`, using `CLIPModel` + `CLIPProcessor` and only `get_image_features` → 512-d.

**P1 Text input** (backend `buildItemText`): `itemName + ". " + category + ". " + description`, cut to 2000 chars.

**P2 Text embedding:** `encode(text, normalize_embeddings=True)` → float32 → round to 6 decimals → list of 384 floats (‖v‖≈1).

**P3 Image embedding**
1. Reject an absolute `image_path` or one containing `..` with 403 PATH_FORBIDDEN.
2. `resolved=(Path(UPLOAD_DIR).resolve()/rel).resolve()`; require `resolved.is_relative_to(root)`, otherwise 403. This also catches symlink escapes.
3. 404 if the file is missing.
4. Reject if the size exceeds `MAX_IMAGE_MB` (413).
5. Pillow `verify()`, then reopen; `format` must be in {JPEG,PNG,WEBP}, otherwise 415.
6. `convert("RGB")` → `processor(images=img, return_tensors="pt")` → `get_image_features` → `v/‖v‖₂` → list of 512 floats.

**P4 Vector storage:** no vector DB. Vectors live as JSON TEXT on `Item`. Matching is brute-force cosine inside the AI service, over at most 200 same-category candidates. The scale path is pgvector, and that is a later migration.

**P5 Embedding lifecycle** (`ensureEmbeddings(itemId)`)
- Embed text; embed the image if `imagePath` exists.
- Atomic write: on success store both vectors and set status READY.
- On any AI failure store nothing for that item and set FAILED.
- Never throws.

**P6 Candidate selection** (`runMatchingForItem`)
- Opposite reportType, `status=ACTIVE`, same category (hard filter), different userId, `embeddingStatus=READY`.
- Only runs if the query item is READY.

**P7 Scoring math** (AI service)
```
normalize inputs defensively: v ← v / max(‖v‖, 1e-12)
cos(a,b)    = a·b
text_score  = clip(cos_text, 0, 1)
image_score = clip((cos_img − F)/(1 − F), 0, 1),  F = IMG_FLOOR = 0.50
              → null unless query AND candidate both have image_embedding (excluded, never 0)
final       = Wt·text_score + Wi·image_score   if image_score ≠ null
            = text_score                        otherwise
Wt=0.60, Wi=0.40 (re-normalized at load so Wt+Wi=1)
round to 4 decimals; sort final desc (tie: text_score desc, id asc); slice top_k
example: text .72, img cos .80 → image_score .60 → final .6·.72+.4·.60 = .672 → MODERATE
```

**P8 Persist & label** (backend)
- Keep `final_score ≥ 0.30` (MATCH_MIN).
- Upsert on `(lostItemId, foundItemId)`; `lostItemId` is always the LOST item, whichever report was created first. Existing rows are never deleted.
- Label: `≥0.70` HIGH, `≥0.45` MODERATE, otherwise LOW.
- Tunables live in `ai-service/.env` (weights, floor) and `constants.js` (thresholds, MATCH_MIN). Change them only in the tuning step.

## 4B. AI Service API (all except `/ai/health` need header `X-Internal-Key`; bind 127.0.0.1; no CORS)

Errors use the shape `{"error":{"code","message"}}`. The FastAPI default 422 body is overridden.

- `GET /ai/health` → 200 `{"status":"ok","device":"cpu|cuda","text_model":"...","image_model":"..."}`
- `POST /ai/text-embedding` — JSON `{"text":"1–2000 chars"}` → 200 `{"embedding":[384],"dim":384}`. Errors: 401 UNAUTHORIZED, 422 VALIDATION_ERROR.
- `POST /ai/image-embedding` — JSON `{"image_path":"found/uuid.jpg"}` → 200 `{"embedding":[512],"dim":512}`. Errors: 401, 403 PATH_FORBIDDEN, 404 IMAGE_NOT_FOUND, 413 IMAGE_TOO_LARGE, 415 UNSUPPORTED_IMAGE, 422.
- `POST /ai/match` — JSON:
  ```
  {"query":{"text_embedding":[384],"image_embedding":[512]|null},
   "candidates":[{"id":"uuid","text_embedding":[384],"image_embedding":[512]|null}],
   "top_k":5}
  ```
  `top_k` is 1–50, default 5. → 200 `{"results":[{"id","text_score","image_score":null|float,"final_score"}]}`. Empty candidates → `[]`. Errors: 401, 413 TOO_MANY_CANDIDATES (>200), 422 (wrong dimension or bad body).
- Any unhandled exception → 500 MODEL_ERROR with no stack trace.

## 4C. Backend REST API

**Conventions**
- Auth: `Authorization: Bearer <JWT>`. Algorithm HS256, payload `{sub,role}`, expiry 7d. `requireAuth` reloads the user from the DB on every request.
- Error body is always `{"error":{"code","message"}}`. A 422 also carries `"fields":{"name":"msg"}`.
- Unknown route → 404 NOT_FOUND. Malformed JSON → 400 BAD_JSON. Unhandled → 500 INTERNAL_ERROR (no stack).
- AI failures are never forwarded; the client sees 503 AI_UNAVAILABLE.

**Shapes**
```
User       {id,name,email,role}
PublicItem {id,reportType,itemName,category,description,location,itemDate:"YYYY-MM-DD",
            imageUrl:"/uploads/found/x.jpg"|null,status,createdAt,isOwner,ownerFirstName}
OwnerItem  PublicItem + {privateDetails:string|null, embeddingStatus:"NONE|READY|FAILED"}
MatchRow   {matchId,finalScore,textScore,imageScore:float|null,label:"HIGH|MODERATE|LOW",
            canClaim:bool,other:PublicItem}
Claim      {id,itemId,lostItemId|null,status,claimDescription,verificationDetails,
            reviewNote|null,reviewedAt|null,createdAt}
```
- `PublicItem` never contains `userId`, `privateDetails`, `imagePath` or embeddings.
- `isOwner` = `item.userId === viewer.id`.
- `ownerFirstName` = first whitespace token of the owner's name.

**Public (no token)**
- `GET /api/health` → 200 `{"ok":true}`
- `GET /api/meta` → 200 `{"categories":[...7],"locations":[...9]}`
- `GET /uploads/*` → static image file.

**Auth**
- `POST /api/auth/register` — JSON `{name(2–100),email,password(≥8)}` → 201 `{token,user:User}`. Email is lowercased; a body `role` is ignored and the role is always USER. Errors: 409 EMAIL_TAKEN, 422.
- `POST /api/auth/login` — JSON `{email,password}` → 200 `{token,user}`. Unknown email and wrong password both return 401 INVALID_CREDENTIALS with the same message. Error: 422.
- `GET /api/auth/me` → 200 `{user}`. Error: 401 TOKEN_INVALID.

**Items (requireAuth)**
- `POST /api/items` — multipart/form-data:

  | Field | Rule |
  |---|---|
  | reportType | LOST\|FOUND |
  | itemName | 2–150 |
  | category | in list |
  | description | 10–1000 |
  | location | in list |
  | itemDate | valid, not future |
  | privateDetails | optional, ≤500 |
  | image | optional file, jpeg/png/webp, ≤5MB |

  → 201 `{item:OwnerItem, matchCount:int}`. Order of operations:
  1. multer parse
  2. zod validate
  3. magic-byte check
  4. write file
  5. insert
  6. ensureEmbeddings
  7. runMatchingForItem, only if READY

  Errors: 400 INVALID_IMAGE, 400 INVALID_UPLOAD (unexpected field), 413 FILE_TOO_LARGE, 422, 401.
- `GET /api/items?type&category&location&q&status&page` → 200 `{items:[PublicItem],page,pageSize:24,total}`.
  - `status` is one of ACTIVE|CLAIMED|RETURNED and defaults to ACTIVE. CLOSED is never listed.
  - `q` is ≤100 chars, `contains` on itemName and description. SQLite is case-insensitive for ASCII; do not pass a `mode` flag.
  - Sorted by `createdAt` desc. Error: 422.
- `GET /api/items/mine` → 200 `{items:[OwnerItem]}`. Register before `/:id`.
- `GET /api/items/:id` → 200 `{item}`: OwnerItem for the owner or an admin, PublicItem for everyone else. Errors: 404 NOT_FOUND, including CLOSED items viewed by a non-owner.
- `PATCH /api/items/:id` — JSON `{"status":"CLOSED"}` only → 200 `{item:OwnerItem}`. Errors: 403 FORBIDDEN, 404, 422.
- `GET /api/items/:id/matches` (owner or admin) → 200 `{item:OwnerItem, matches:[MatchRow]}`.
  - Sorted by `finalScore` desc; only rows whose `other` is ACTIVE.
  - `other` is a PublicItem.
  - `canClaim` = `other.reportType==="FOUND" && other.status==="ACTIVE" && other.userId!==viewer.id && no PENDING claim on other`.
  - Errors: 403, 404.
- `POST /api/items/:id/rematch` (owner or admin) → 200 `{matchCount, embeddingStatus}`. Re-runs ensureEmbeddings if status isn't READY, then runMatchingForItem. Errors: 403, 404, 503 AI_UNAVAILABLE if the item is still not READY afterwards.

**Dashboard (requireAuth)**
- `GET /api/dashboard/summary` → 200 `{totalReports,activeLost,activeFound,potentialMatches,pendingClaims,recent:[OwnerItem×5]}`.
  - All counts are scoped to the viewer's own items.
  - `potentialMatches` = Match rows touching the viewer's ACTIVE items whose other item is ACTIVE.
  - `pendingClaims` = the viewer's own submitted PENDING claims (assumption).

**Claims (requireAuth)**
- `POST /api/claims` — JSON `{itemId,lostItemId?,claimDescription(20–1000),verificationDetails(10–1000)}` → 201 `{claim:Claim}`.
  - 404 if the item is not found.
  - 400 INVALID_CLAIM_TARGET if the item is not FOUND+ACTIVE, or if `lostItemId` is not a LOST item.
  - 403 OWN_ITEM if claimant is the finder.
  - 403 FORBIDDEN if `lostItemId` is not owned by the claimant.
  - 409 CLAIM_EXISTS if a PENDING claim already exists on the item.
  - 422 on invalid fields.
- `GET /api/claims/my` → 200 `{claims:[{id,status,claimDescription,createdAt,reviewedAt,reviewNote,item:PublicItem}]}`, newest first.

**Admin (requireAuth + requireAdmin; non-admin → 403 FORBIDDEN on every route)**
- `GET /api/admin/stats` → 200 `{users,lostReports,foundReports,pendingClaims}`.
- `GET /api/admin/claims?status=PENDING` → 200 `{claims:[{id,status,claimDescription,verificationDetails,reviewNote,createdAt,claimant:{name,email},item:OwnerItem,lostItem:PublicItem|null}]}`. `item.privateDetails` is included. `status` is optional; no filter means all.
- `PATCH /api/admin/claims/:id` — JSON `{action:"APPROVE"|"REJECT"|"COMPLETE",note?}` → 200 `{claim:Claim,item:OwnerItem}`. Each action is a single `prisma.$transaction`:
  - APPROVE: claim PENDING→APPROVED, item→CLAIMED, set `reviewedById` and `reviewedAt`.
  - REJECT: `note` required; claim PENDING→REJECTED; item stays ACTIVE.
  - COMPLETE: claim APPROVED→COMPLETED, item→RETURNED, linked lost item→RETURNED if present.
  - Errors: 404, 409 INVALID_TRANSITION, 422 (missing note on REJECT, bad action).
- `GET /api/admin/items?status&type&page` → 200 `{items:[OwnerItem],page,pageSize:24,total}`, all statuses.
- `DELETE /api/admin/items/:id` → 200 `{item:OwnerItem}` with status set to CLOSED (soft remove). Error: 404.

**HTTP code summary**

| Code | Error codes |
|---|---|
| 400 | BAD_JSON, INVALID_IMAGE, INVALID_UPLOAD, INVALID_CLAIM_TARGET |
| 401 | TOKEN_INVALID, INVALID_CREDENTIALS |
| 403 | FORBIDDEN, OWN_ITEM |
| 404 | NOT_FOUND |
| 409 | EMAIL_TAKEN, CLAIM_EXISTS, INVALID_TRANSITION |
| 413 | FILE_TOO_LARGE |
| 422 | VALIDATION_ERROR |
| 500 | INTERNAL_ERROR |
| 503 | AI_UNAVAILABLE |

**aiClient.js:** native `fetch`, header `X-Internal-Key`. Timeouts: 20s for text and match, 30s for image. A network error, timeout or 5xx throws `AppError(503,"AI_UNAVAILABLE")`.

---

# SECTION 5: Antigravity Execution Sequence

**Rules**
- Commands are POSIX shell, run from repo root `FindItAI/`.
- Run `git commit -m "S<n>"` after each step passes.
- Do not advance until the expected output matches.
- Servers are assumed running where noted:
  - AI: `cd ai-service && python -m uvicorn app.main:app --host 127.0.0.1 --port 8000`
  - API: `cd backend && npm run dev`
- Node tests wipe Item/Match/Claim in the dev DB. Re-run `npm run seed:demo` afterwards.
- Keep the key `dev-internal-key-123` in both `.env` files.

**Step 1 — Repo skeleton and env contracts**
- Files: `.gitignore` (ignore `node_modules .env backend/uploads/* *.db __pycache__ .venv dist`), `README.md` stub, root `package.json`, both `.env.example` files, empty dirs from the Section 1 tree. Copy each `.env.example` to `.env` with `UPLOAD_DIR` set to the real absolute path. Run `git init`.
- Verify: `git check-ignore backend/.env ai-service/.env`
- Expect: both paths printed.

**Step 2 — AI Python env and model warm-up**
- Files: `ai-service/requirements.txt`, `scripts/warmup_models.py` (print `device=…`, `text_dim=…`, `image_dim=…`). Create `.venv`, then `pip install -r requirements.txt`.
- Verify: `cd ai-service && python scripts/warmup_models.py`
- Expect: `text_dim=384` and `image_dim=512`.

**Step 3 — FastAPI skeleton, auth key, health**
- Files: `app/__init__.py`, `config.py`, `model_loader.py`, `security.py`, `errors.py`, `schemas.py`, `main.py` (lifespan loads models once, `/ai/health` only).
- Verify: `curl -s http://127.0.0.1:8000/ai/health`
- Expect: JSON with `"status":"ok"` and a `device` field.

**Step 4 — Text embedding endpoint**
- Files: `app/text_embeddings.py`, route in `main.py`, `scripts/sanity_text.py` (prints the wallet-pair cosine and two unrelated-pair cosines; exit 1 if the pair is not higher).
- Verify: `curl -s -X POST http://127.0.0.1:8000/ai/text-embedding -H "X-Internal-Key: dev-internal-key-123" -H "Content-Type: application/json" -d '{"text":"black leather wallet"}' | python -c "import sys,json;d=json.load(sys.stdin);print(d['dim'],round(sum(x*x for x in d['embedding'])**.5,3))"`
- Expect: `384 1.0`.

**Step 5 — Image embedding endpoint and path guard**
- Files: `app/image_embeddings.py`, route in `main.py`, `scripts/make_fixture_images.py` (writes 3 synthetic JPEGs `_fixture_a/b/c.jpg` to `backend/seed-data/images/`), `scripts/sanity_image.py` (runs in-process with FastAPI `TestClient` and a temp `UPLOAD_DIR`; asserts dim 512, norm≈1, self-cosine ≈1.0, `../x` returns 403, a renamed .txt returns 415; prints PASS).
- Verify: `python ai-service/scripts/sanity_image.py`
- Expect: last line `PASS`.

**Step 6 — Similarity, matching, /ai/match**
- Files: `app/similarity.py`, `app/matching.py`, route in `main.py`, `tests/test_similarity.py`, `tests/test_match_api.py`, `tests/test_path_guard.py`. Tests cover:
  - clip bounds
  - the null-image candidate has `final_score==text_score`
  - results sorted descending
  - 422 on a wrong dimension
  - 413 on 201 candidates
  - 401 without the key
  - 403 on traversal
  - the worked example yields 0.672
- Verify: `cd ai-service && python -m pytest -q tests`
- Expect: all tests pass.

**Step 7 — Backend scaffold**
- Files: `backend/package.json` (`npm install`), `server.js`, `src/app.js`, `config/env.js`, `utils/AppError.js`, `utils/asyncHandler.js`, `middleware/errorHandler.js`, `middleware/validate.js`. Behaviour: helmet, CORS limited to FRONTEND_ORIGIN, JSON limit 1mb, `/api/health`, 404 handler, central error shape.
- Verify: `curl -s http://127.0.0.1:4000/api/health`
- Expect: `{"ok":true}`.

**Step 8 — Prisma schema, constants, seed users**
- Files: `prisma/schema.prisma`, `src/config/prisma.js` (named export `prisma`), `src/config/constants.js`, `prisma/seed.js` (upsert admin + alice@demo.test + bob@demo.test with bcryptjs). Run `cd backend && npx prisma migrate dev --name init --skip-seed`.
- Verify: `cd backend && npx prisma db seed && npx prisma db seed && node --input-type=module -e "import {prisma} from './src/config/prisma.js'; console.log(await prisma.user.count(), await prisma.user.count({where:{role:'ADMIN'}}))"`
- Expect: `3 1`.

**Step 9 — Authentication**
- Files: `utils/jwt.js`, `utils/validators.js`, `middleware/auth.js`, `controllers/auth.controller.js`, `routes/auth.routes.js`, `scripts/token.js` (logs in via HTTP and prints the JWT), `tests/_helpers.js`, `tests/auth.test.js`, `requests.http`. Tests cover:
  - register returns 201 with role USER even when the body sends `role:"ADMIN"`
  - duplicate returns 409
  - wrong password and unknown email return an identical 401
  - `/me` without a token returns 401
  - an expired or garbage token returns 401 TOKEN_INVALID
- Verify: `cd backend && node --test tests/auth.test.js`
- Expect: all pass, 0 fail.

**Step 10 — Meta endpoint and AI client**
- Files: `routes/meta.routes.js`, `services/aiClient.js`, `scripts/smoke-ai.js` (prints `OK <len>`, or `AI_UNAVAILABLE` and exits 0).
- Verify: `cd backend && node scripts/smoke-ai.js`
- Expect: `OK 384` (AI up).

**Step 11 — Create item with upload**
- Files: `middleware/upload.js`, `utils/imageValidation.js`, `utils/serializers.js`, `routes/items.routes.js`, `controllers/items.controller.js` (createItem only), mount `/uploads` in `app.js`, `tests/items.test.js` (create cases). Cases:
  - 201 with a row and a file on disk
  - text file renamed .jpg → 400 INVALID_IMAGE
  - 6MB file → 413
  - .gif → 400
  - missing itemName → 422
  - future date → 422
  - no token → 401
- Verify: `cd backend && node --test tests/items.test.js`
- Expect: all pass.

**Step 12 — List, mine, read, close**
- Files: `items.controller.js` (listItems, listMine, getItem, patchItem); extend `tests/items.test.js` with privacy cases:
  - a bob-viewed list and detail contain none of `privateDetails|userId|imagePath|mbedding`
  - an owner detail includes `privateDetails`
  - bob PATCH on alice's item → 403
  - a CLOSED item viewed by a non-owner → 404
  - `/mine` is not shadowed by `/:id`
- Verify: `cd backend && node --test tests/items.test.js`
- Expect: all pass.

**Step 13 — Embedding service**
- Files: `services/embeddingService.js` (buildItemText, ensureEmbeddings), hook in createItem, `scripts/inspect-item.js` (`--latest` prints `<status> <textLen> <imageLen>`), `tests/ai-down.test.js` (sets `AI_SERVICE_URL=http://127.0.0.1:9` before import; create returns 201 with FAILED).
- Verify: `python ai-service/scripts/make_fixture_images.py && T=$(node backend/scripts/token.js alice@demo.test) && curl -s -o /dev/null -w "%{http_code}\n" -X POST http://127.0.0.1:4000/api/items -H "Authorization: Bearer $T" -F reportType=LOST -F itemName="Black wallet" -F category="Bags and Wallets" -F description="Black leather wallet lost near library" -F location="Main Library" -F itemDate=$(date +%F) -F image=@backend/seed-data/images/_fixture_a.jpg && node backend/scripts/inspect-item.js --latest && cd backend && node --test tests/ai-down.test.js`
- Expect: `201`, then `READY 384 512`, then the ai-down tests pass.

**Step 14 — Matching, matches, rematch, dashboard**
- Files: `utils/scoreLabel.js`, `services/matchService.js`, hook in createItem after ensureEmbeddings, `items.controller.js` (getMatches, rematch), `controllers/dashboard.controller.js`, `routes/dashboard.routes.js`, `tests/matching.test.js`. Cases:
  - alice LOST "Black leather wallet near library" + bob FOUND "Dark black wallet close to the library", both in Bags and Wallets → exactly 1 Match with `textScore>0.5`
  - FOUND "Blue water bottle" in the same category scores lower
  - a different-category candidate is excluded
  - FOUND-first then LOST gives an identical pair with correct orientation
  - `/matches` is sorted descending with no `privateDetails` on `other`
  - bob GET on alice's `/matches` → 403
  - rematch flips FAILED→READY once the AI is up
  - dashboard counts equal DB counts
- Verify: `cd backend && node --test tests/matching.test.js`
- Expect: all pass.

**Step 15 — Claims**
- Files: `controllers/claims.controller.js`, `routes/claims.routes.js`, `tests/claims.test.js`. Cases:
  - own item → 403 OWN_ITEM
  - second claim → 409 CLAIM_EXISTS
  - claim on a LOST item → 400
  - `lostItemId` not owned by the claimant → 403
  - valid claim → 201 and appears PENDING in `/claims/my`
  - `canClaim` flips to false after a PENDING claim exists
- Verify: `cd backend && node --test tests/claims.test.js`
- Expect: all pass.

**Step 16 — Admin endpoints**
- Files: `services/claimService.js`, `controllers/admin.controller.js`, `routes/admin.routes.js`, `tests/admin.test.js`. Cases:
  - bob gets 403 on all 5 admin routes
  - APPROVE → item CLAIMED, then a second APPROVE → 409
  - REJECT without a note → 422
  - REJECT with a note → item stays ACTIVE
  - COMPLETE → claim COMPLETED, item and linked lost item RETURNED
  - COMPLETE straight from PENDING → 409
  - DELETE → status CLOSED
  - `/admin/claims` includes `item.privateDetails`
- Verify: `cd backend && node --test tests/admin.test.js`
- Expect: all pass.

**Step 17 — Demo dataset, export, evaluation**
- Files:
  - `seed-data/items.json`: 24 reports = 10 LOST/FOUND pairs + 4 distractors.
    - LOST reports belong to alice, FOUND to bob.
    - Different wording on each side.
    - Photo coverage: 5 pairs with both photos, 2 pairs with one photo, 3 pairs text-only.
    - ≥2 same-category different-object distractors with photos.
    - 1 pair with similar text but a different category.
  - `seed-data/ground_truth.json`: lost key → found key.
  - `prisma/seed-demo.js`: clears Item/Match/Claim only, copies images into UPLOAD_DIR, then runs create → ensureEmbeddings → runMatchingForItem. A missing image file logs a warning and falls back to text-only.
  - `scripts/export-eval.js`: writes `ai-service/eval/data.json` as `{items:[{key,type,category,text_embedding,image_embedding}],pairs:[[lostKey,foundKey]]}`.
  - `ai-service/eval/evaluate.py`:
    - Imports `app.similarity`.
    - For each LOST item with a partner, ranks same-category FOUND items under three scorers: text-only, image-only (n reported; items without images excluded), and combined.
    - Prints a 3×3 table of Top-1, Hit@3 and MRR, and writes `docs/eval_results.md` with n, date and config.
- Verify: `cd backend && npm run seed:demo && npm run export:eval && cd ../ai-service && python eval/evaluate.py`
- Expect: seed output `24 items, 24 READY, N matches`, then the 3-method × 3-metric table, then `docs/eval_results.md` written.

**Step 18 — Tune, harden, finalize**
- Files:
  - Tuning: adjust one knob at a time in this order: `IMG_FLOOR`, weights, label thresholds, `MATCH_MIN`. Re-run Step 17's evaluate after each change and stop when Top-1 stops improving. Append a tuning log to `docs/eval_results.md` including the note "tuned on same 24-report set; results optimistic". Re-run `seed:demo`.
  - `backend/tests/security.test.js` covering:
    - generic login error
    - role escalation ignored
    - 403 on admin routes
    - cross-user `/matches` and PATCH → 403
    - no private fields in public JSON
    - upload rejections (.txt, 6MB, .gif)
    - AI call without the key → 401
    - AI traversal → 403
    - a no-photo report matched on text only, with `imageScore: null`
  - `docs/TEST_CHECKLIST.md`, final `requests.http`, and a `README.md` that gives setup and run steps, an env table, ports (API 4000, AI 8000) and demo accounts.
- Verify: `cd backend && node --test tests/ && cd ../ai-service && python -m pytest -q tests && cd ../backend && npm run seed:demo`
- Expect: all Node and pytest tests pass, and the seed prints `24 items, 24 READY`.