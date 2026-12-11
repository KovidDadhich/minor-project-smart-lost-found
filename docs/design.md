# FindIt AI: Design System (adapted from Airbnb)

This is the sole source of truth for visuals. It replaces the PRD's indigo palette and sidebar layout. Light mode only. shadcn/ui components are restyled to these tokens in `index.css`, and shadcn defaults never ship.

Dropped from the Airbnb reference: hero and marketing bands, footer, product tabs, date picker, reviews, host card, rating laurels, Luxe/Plus colors, and the `uppercase-tag` token.

## 1. Color Palette & Semantic Roles

**Surfaces and lines**

| Token | Hex | Use |
|---|---|---|
| canvas | `#FFFFFF` | Page background, nav, cards, drawer, dialogs |
| surface-soft | `#F7F7F7` | Dropzone fill, disabled fields |
| surface-strong | `#F2F2F2` | Icon-button circles, no-photo placeholder, skeleton blocks |
| card | `#FFFFFF` | Form and info panels (1px hairline border) |
| hairline | `#DDDDDD` | Default 1px border, input outline |
| hairline-soft | `#EBEBEB` | Dividers, table row lines, score-bar track |
| border-strong | `#C1C1C1` | Dashed dropzone border |
| scrim | `#000000` at 50% | Drawer and dialog backdrop |

**Text:** ink `#222222` (titles, body), body `#3F3F3F` (long copy), muted `#6A6A6A` (metadata, labels), muted-soft `#929292` (disabled only).

**Actions**

| Token | Hex | Use |
|---|---|---|
| primary | `#FF385C` | Primary CTA, search orb, wordmark |
| primary-active | `#E00B41` | Pressed state |
| primary-disabled | `#FFD1DA` | Disabled CTA (white text) |
| on-primary | `#FFFFFF` | Text on primary |
| error | `#C13515` (hover `#B32505`) | Inline errors, rejected state |

**Semantic badges** (11px/600, pill, padding 4px 10px, 1px border)

| Badge | Background | Text | Border |
|---|---|---|---|
| Lost | `#FFF1E5` | `#9A4A00` | `#F5D2AE` |
| Found | `#E7F3FF` | `#0B5CAD` | `#BBD9F5` |
| AI: High similarity | `#E6F4EA` | `#0F6B35` | `#BFE3CB` |
| AI: Moderate similarity | `#FFF8DB` | `#7A5B00` | `#F0E2A0` |
| AI: Low similarity | `#F2F2F2` | `#6A6A6A` | `#DDDDDD` |

The confidence badge always renders as `87% · High similarity`.

**Status chips** (same shape as badges)

| Status | Palette |
|---|---|
| Active | `#F2F2F2` bg, ink text |
| Pending, Claimed | Moderate palette |
| Approved, Completed, Returned | High palette |
| Rejected | `#FDECEA` bg, `#C13515` text, `#F5C6BD` border |
| Closed | Low palette |

The Lost/Found/confidence/status hexes are my additions, because Airbnb has no equivalent. Every other value is taken from the Airbnb file. Rausch is never used on a badge.

## 2. Typography & Spacing

**Font:** Inter Variable via `@fontsource-variable/inter`. This is the substitute your Airbnb file sanctions for Airbnb Cereal VF. The stack is `Inter, -apple-system, system-ui, Roboto, "Helvetica Neue", sans-serif`. Use only weights 400, 500, 600 and 700.

| Role | Size / weight | Line height | Color |
|---|---|---|---|
| Page title, stat numbers | 28 / 700 | 1.43 | ink |
| Detail-page item name | 22 / 500, tracking -0.44px | 1.18 | ink |
| Section head | 20 / 600, tracking -0.18px | 1.2 | ink |
| **Item title (card)** | 16 / 600 | 1.25 | ink |
| Body | 16 / 400 | 1.5 | ink or body |
| **Item metadata** (category, location, date) | 14 / 400 | 1.43 | muted |
| Field label, caption | 14 / 500 | 1.29 | muted |
| Helper, legal | 13 / 400 | 1.23 | muted |
| Badge | 11 / 600 | 1.18 | per badge |
| Button | 16 / 500 (small: 14 / 500) | 1.25 | per variant |
| **Match score (drawer only)** | 64 / 700, tracking -1px | 1.1 | ink |

**Spacing:** the base unit is 4px. Tokens are 2, 4, 8, 12, 16, 24, 32, 48 and 64.

- Card gutter is 16px.
- Panel and form padding is 24px.
- Card meta block starts 12px below the photo.
- Page vertical bands are 48–64px.
- Top nav is 80px tall on desktop and 64px on mobile, with a 1px `hairline-soft` bottom line.

**Grid**

- Content max width is 1280px, centered.
- Page padding is 24px below 744px, 40px at 744px and above, and 80px at 1128px and above.
- Item grid is 1 column below 744px, 2 columns from 744 to 1127px, and 4 columns from 1128px up. Drop columns at breakpoints and never reflow rows.
- Detail page is capped at 1080px, with a 64% content column and a 32% sticky rail. Below 744px the rail becomes a sticky bottom bar.
- Tailwind breakpoints: `sm` = 744, `lg` = 1128, `xl` = 1440.

## 3. Core Component Rules

**Elevation.** There is exactly one shadow, `--shadow-float`: `0 0 0 1px rgba(0,0,0,.02), 0 2px 6px rgba(0,0,0,.04), 0 4px 8px rgba(0,0,0,.1)`. Everything else is flat. **Radii** are 8px (buttons, inputs), 14px (cards, photos, panels), 20px (dialogs), and full (pills, circles).

**Buttons**

- Primary: `#FF385C` fill, white text, 8px radius, 48px height, 14×24 padding. Active is `#E00B41`. Disabled is `#FFD1DA`.
- Secondary: white fill, 1px ink border, ink text.
- Tertiary: plain ink text, underlined on hover.
- Pill CTA: for compact use only (search orb is 48px circular primary).
- Focus-visible on every control is a 2px ink outline with 2px offset.

**Inputs.** 56px tall, white, 1px `hairline`, 8px radius, 14×12 padding. The label sits above in 14/500 muted. On focus the border becomes 2px ink, with no glow or ring. Error is a 1px `#C13515` border with 14px `#C13515` helper text.

**Photo-first item card**

- The card wrapper is white, with no border and no shadow at rest.
- The photo is **1:1 (`aspect-square`)**, `object-cover`, **14px radius**, lazy-loaded.
- The Lost/Found badge sits 12px from the photo's top-left. On match cards the confidence badge sits top-right.
- Hover applies `--shadow-float` to the photo wrapper over 150ms, with no scale or translate.
- Meta sits 12px below the photo. Line 1 is the title (16/600, one-line truncate). Line 2 is `Category · Location` (14/400 muted). Line 3 is `Lost 12 Dec` or `Found 12 Dec` (14/400 muted).
- No-photo fallback: a `#F2F2F2` 1:1 block with a centered Lucide category icon (32px, muted, stroke 1.5). It never uses stock art.

**Filter pills**

- Pills are 40px tall, full radius, 16px horizontal padding, 1px `hairline`, white fill, 14/500 ink.
- Hover darkens the border to ink.
- Selected is `#222222` fill with white text. It is never Rausch.
- The row has an 8px gap and scrolls horizontally with the scrollbar hidden.
- Type toggle (All / Lost / Found) and category pills (All + 7 categories) are pills. The location filter is a pill-styled select with a chevron. Its popover has a 14px radius, `--shadow-float` and 40px rows.
- The keyword search is a single 56px pill (full radius, 1px `hairline`, `--shadow-float` at rest) ending in a 48px Rausch orb with a white Lucide `Search` icon.

**Upload dropzone**

- Rest: `#F7F7F7` fill, 1.5px dashed `#C1C1C1`, 14px radius, min-height 200px. Centered Lucide `ImagePlus` (32px, muted), "Drag a photo or browse" (16/500 ink), and "JPG, PNG or WebP · max 5 MB" (14 muted).
- Drag-over: white fill, 2px solid ink border.
- Filled: the preview fills the box at 14px radius, with a 32px `icon-button-circle` (`X`) top-right.
- Error: 1px `#C13515` border plus 14px `#C13515` message below. No request is fired.
- Uploading: the preview is dimmed to 60% and the form submit is disabled.

**AI match drawer** (shadcn Sheet, right-anchored)

- Width is 480px at 744px and above, and full-screen below. It has a white fill, `--shadow-float`, and a `#000` 50% scrim.
- Header is 64px, with a 16/600 title and a 32px circular close button.
- Body padding is 24px. Order inside: the score block (64/700 percentage, confidence badge, and a 13px muted line "Similarity is a ranking signal, not proof of ownership"), then two 1:1 photos side by side labelled "Your report" and "This match" (14px radius), then score rows, then detail rows.
- Score rows are label, percentage, and an 8px-high bar (track `#EBEBEB`, fill `#222222`, full radius). The image row reads "Not compared · no photo" in muted text when `imageScore` is null. Never render 0%.
- Footer is sticky, with 16×24 padding and a `hairline-soft` top line. It holds one full-width 48px primary CTA and a tertiary link.
- States:
  - Loading: `#F2F2F2` skeleton blocks at 14px radius, with no shimmer.
  - Ready: the layout above.
  - Error: `#C13515` message plus a secondary "Try again" button.
  - AI offline: a `#FFF8DB` banner reading "AI matching is unavailable. Matches will appear after a retry."
  - Claim form: the body is replaced by the form and the footer shows primary "Send claim" plus tertiary "Back".
  - Claim pending: the primary CTA becomes disabled "Claim pending".
  - Not claimable: the primary CTA is replaced by secondary "View full report".

**Dialogs.** 20px radius, white, `--shadow-float`, 24px padding, 50% scrim, and primary action bottom-right.

**Tables (admin and claims).** No zebra striping and no outer border. Rows are separated by 1px `hairline-soft` with 16px vertical padding. Headers are 14/500 muted. Wide tables scroll inside an `overflow-x-auto` container.

**Top nav.** The wordmark "FindIt AI" is flush left in `#FF385C` at 20/700. Tabs sit centered at 16/600, with muted for inactive and ink plus a 2px ink underline for active. The account menu is flush right. Below 744px it collapses to a logo plus a hamburger that opens a Sheet.

## 4. Anti-Slop Guardrails

1. **One accent, used on actions only.** Rausch appears on the primary CTA, search orb, wordmark and pressed state, and nowhere else. This means no gradients, no glassmorphism, no emoji used as icons, no dark mode, no second accent hue. Lucide icons only, at 16/20/24px, stroke 1.5–2.
2. **Flat with one shadow and a fixed radius scale.** Only `--shadow-float` exists, and only on hover and on elevated surfaces (drawer, dialog, dropdown, search pill). Radii are 8, 14, 20 or full only. Never stack a shadow on top of a border. Never use scale, bounce or parallax effects.
3. **Honest AI.** Every score shows its percentage, its three-tier label, and the "ranking signal, not proof of ownership" line (full in the drawer, one-line on lists). Never say "verified", "guaranteed" or "confirmed match". A missing image score shows "No photo", never 0%. Approval is always shown as an admin decision, never as an AI result.
4. **Privacy is visible, and content is real.** Anything private (`privateDetails`, claim verification text) carries a Lucide `Lock` icon and the label "Only visible to you and admins". Never render private fields on a public surface. Never use placeholder illustrations or invented data. Empty states are one line of ink text plus one action.