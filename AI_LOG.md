# AI Interaction Log

A chronological record of key AI-assisted prompts during development, including cases where AI output contained errors, how they were caught, and how they were fixed.

---

## Interaction 1 — Initial Schema Design

**Prompt summary:**
"Design a MySQL schema for a visitor photo slideshow app with users, visitors, photos, slideshow settings, and upload batches. Include consent tracking and per-visitor access control."

**AI output:**
Produced a clean `schema.sql` with all requested tables. Initial `photos` table used `status ENUM('approved','rejected','pending')` matching common moderation workflows.

**Outcome:** Accepted as a starting point; status values later changed to `active`/`inactive` for simplicity.

---

## Interaction 2 — Auth AJAX endpoint (`api/auth.php`)

**Prompt summary:**
"Build a PHP PDO AJAX endpoint for register, login, logout, and password reset. Block `inactive` users. Use CSRF tokens. Return JSON."

**AI output:**
Endpoint built correctly. However, the password-reset flow returned the raw token to the browser in the JSON response (intended for display in local dev), but also attempted to `mail()` it — which fails silently on XAMPP without SMTP.

**Error caught by:** Manual test — the reset form showed a spinner forever because `mail()` returned `false` and the JSON success response was inside the `mail()` success block.

**Fix applied:** Wrapped JSON success response outside the `mail()` call; added an `APP_ENV=local` check to include the token in the response body for local display only.

---

## Interaction 3 — Upload AJAX endpoint (`api/upload.php`)

**Prompt summary:**
"Build a PHP multi-photo upload endpoint. Validate MIME type, extension, min/max count, and file size from `slideshow_settings`. Generate UUID filenames. Store `upload_batch_id`. Return JSON feedback."

**AI output:**
Mostly correct. Two issues found:

1. **Missing `post_max_size` overflow guard** — when the total POST body exceeds PHP's `post_max_size`, `$_FILES` and `$_POST` are both empty but the script returned a confusing "no files selected" error.

2. **`$visitor` variable used before assignment** — for authenticated (non-visitor) uploads, `$visitor` was never assigned, causing a PHP notice when building the success response.

**Errors caught by:** Code review — grep for `$visitor` usage showed it was only assigned inside the visitor-resolution branch.

**Fixes applied:**
- Added an early guard: `if ($_SERVER['CONTENT_LENGTH'] > 0 && empty($_FILES) && empty($_POST)) { jsonResponse(['ok'=>false,'message'=>'Upload too large.'], 413); }`
- Initialised `$visitor = null;` before the visitor-resolution block.

---

## Interaction 4 — `fetchSlideshowOverview()` return key mismatch ⚠️ AI Error

**Prompt summary (audit phase):**
"Audit the codebase for bugs. Rename ambiguous return keys in `fetchSlideshowOverview()` to avoid confusion between old and new status names."

**AI output:**
The function's two return arrays were updated correctly, but `index.php` and `api/status.php` still read the old key names. The mismatch caused a PHP notice on every home page load.

**Error caught by:** Browser with PHP error display on; "Undefined index: approved_count" appeared in source.

**Fix applied:** Updated all call sites to use the new key names returned by `fetchSlideshowOverview()`.

---

## Interaction 5 — DB connection blocked by empty password ⚠️ AI Error

**Prompt summary:**
"Fix DB connection — XAMPP root has no password, app refuses to connect."

**AI output:**
The DB config function checked `$pass === null` and threw an exception when `DB_PASS=` (empty string) was read from `.env`, since the env loader returned an empty string instead of null, and `envValue()` returned a non-null empty string — so the null check passed but the connection still failed due to a logic quirk.

**Error caught by:** Running the app locally — homepage showed "Database not configured" despite `.env` being correct.

**Fix applied:** Changed the guard to only check `$dbName` and `$user` for empty; `$pass` is allowed to be an empty string (valid for XAMPP default setup).

---

## Interaction 6 — UI Overhaul (Sweet & Simple Theme)

**Prompt summary:**
"Change the full UI color and all .md files. Simple, sweet UI. Remove unique demo data like atrium/keynote text. Fix any structural issues."

**AI output:**
- Replaced the indigo/violet corporate palette with a warm rose-pink & purple pastel scheme.
- Rewrote all 4 markdown docs (`README.md`, `ARCHITECTURE.md`, `ASSUMPTIONS.md`, `AI_LOG.md`).
- Removed demo placeholder text ("Main Atrium Arrival", "Evening Keynote Crowd", "alex_studio" etc.).
- Fixed the DB password blank-string bug in `config/database.php`.
- Updated app title from "PrismFrame" to "SnapWall" across all pages.

**Outcome:** Accepted. All pages now use the warm sweet theme.
