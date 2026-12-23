# Design Assumptions & Gap Decisions

Every design decision or spec gap encountered while building SnapWall, with the option chosen and the reason.

---

## Database & Schema

| # | Gap / Ambiguity | Decision | Reason |
|---|---|---|---|
| 1 | `photos.status` values not specified | Used `'active'` / `'inactive'` | Simple binary flag; valid uploads go live immediately. |
| 2 | No `upload_batches` table in initial spec | Added `upload_batches (id, visitor_id, user_id, created_at)` | Required to group files from one multi-upload; batch ID generated before any file is written to prevent race conditions. |
| 3 | `slideshow_settings` column names not specified | Used `slideshow_enabled`, `slideshow_seconds`, `transition_style`, `allow_guest_uploads`, `min/max_photos_per_upload`, `min/max_file_size_mb`, `allowed_extensions`, `max_caption_length` | Descriptive snake_case names matching spec bullets. |
| 4 | Only one row of slideshow settings needed | Hardcoded `WHERE id = 1` | Single-venue app; no multi-tenancy needed. |
| 5 | `visitor_access` columns not specified | Added `upload_enabled TINYINT(1)` and `slideshow_enabled TINYINT(1)` | Admin panel needs per-visitor toggles for both independently. |

---

## Authentication & Roles

| # | Gap | Decision | Reason |
|---|---|---|---|
| 6 | No spec for first admin | Documented manual SQL `UPDATE users SET role = 'admin' …` in README | Avoids a seeder script dependency; acceptable for a local app. |
| 7 | "Block inactive users" scope | Block at login check and at every upload attempt | A user activated while browsing would otherwise need to log out and back in. |
| 8 | Password-reset token expiry not specified | 1 hour (`expires_at = NOW() + INTERVAL 1 HOUR`) | Standard convention; short enough to limit exposure. |
| 9 | Reset tokens: single-use vs multi-use | Single-use — deleted on first valid redemption | Prevents replay attacks. |
| 10 | Session cookie name | `VSS_SESSION` (configurable via `.env`) | Avoids collision with other XAMPP apps on `localhost`. |

---

## Visitor Identification

| # | Gap | Decision | Reason |
|---|---|---|---|
| 11 | Visitor matching mechanism | 32-byte random token, SHA-256 hashed in DB as `visitor_token_hash`, stored as `VSS_VISITOR_TOKEN` cookie | Tokens are unguessable; hashing in DB means a DB leak doesn't expose raw tokens. |
| 12 | Cookie lifetime | 1 year (`time() + 31536000`) | Long enough that a returning visitor at the next event is still recognised. |
| 13 | Display name uniqueness | Not enforced — two visitors can share a name | Practical for events; enforcing uniqueness would add friction. |
| 14 | `visitor_access` row creation timing | Created immediately when a new visitor row is inserted | Avoids NULL-row edge cases; `upload_enabled = 1`, `slideshow_enabled = 1` by default. |

---

## File Upload

| # | Gap | Decision | Reason |
|---|---|---|---|
| 15 | Stored filename format | `vss_{date}_{uuid}.{ext}` — all lowercased | UUID prevents collisions; date prefix aids debugging in `uploads/`. |
| 16 | Max upload size source of truth | `slideshow_settings.max_file_size_mb` (default 3 MB) | Gives admin live control without editing `php.ini`. |
| 17 | MIME validation method | `finfo_open(FILEINFO_MIME_TYPE)` server-side + extension allowlist | Extension alone is spoofable; MIME alone can lie; both together are robust. |
| 18 | `public_consent` field | `TINYINT(1)` with `consented_at DATETIME` | Records when consent was given, not just that it was. |
| 19 | Simultaneous upload safety | `upload_batch_id` FK generated before the loop; filenames are UUIDs | Two browsers uploading at the same millisecond get different batch IDs — no overwrites. |

---

## Slideshow Player

| # | Gap | Decision | Reason |
|---|---|---|---|
| 20 | AJAX poll interval | Fixed at 10 s | Slide duration controls display time; poll interval controls freshness. |
| 21 | "Empty queue" fallback | Full-screen placeholder message + automatic retry | Blank screen is confusing; placeholder keeps the display alive. |
| 22 | "Connection lost" vs "empty queue" | Distinguished by HTTP status | Gives clearer on-screen messaging. |
| 23 | DB password blank by default | Allowed empty string for `DB_PASS` | XAMPP default root has no password; blocking on empty string breaks local setup. |
