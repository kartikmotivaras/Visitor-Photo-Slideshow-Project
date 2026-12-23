# Manual Test Plan — SnapWall

**Environment:** XAMPP, `http://localhost/Anti/`, DB `slideshow` imported, `.env` configured.

---

## Legend

| Symbol | Meaning |
|---|---|
| ✅ | Test passed |
| ❌ | Test failed |
| — | Not yet run |

---

## 1. Environment & DB Setup

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| ENV-01 | Home page loads | Open `http://localhost/Anti/` with `APP_ENV=local` | Page renders, zero PHP warnings | — |
| ENV-02 | DB not connected fallback | Set wrong `DB_PASS` in `.env`; refresh | Shows "Database not configured" notice, page still renders | — |
| ENV-03 | Schema not imported fallback | Drop all tables; refresh | Shows "schema not ready" notice, no 500 error | — |
| ENV-04 | Empty DB_PASS allowed | Leave `DB_PASS=` blank (XAMPP default); refresh | App connects successfully | — |

---

## 2. Home Page

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| HOME-01 | Slideshow status shows correctly | With `slideshow_enabled = 1` in DB | Live badge visible | — |
| HOME-02 | Approved photo count displays | Upload 2 photos; reload home | Count shows ≥ 2 | — |
| HOME-03 | Hero preview carousel renders | ≥ 1 active photo in DB | Thumbnail carousel visible | — |
| HOME-04 | Admin link hidden from guest | Browse as guest (no session) | "Admin Panel" link not visible | — |
| HOME-05 | Admin link visible to admin | Log in as admin; check nav | "Admin Panel" link visible | — |
| HOME-06 | Upload button links correctly | Click "Upload Photos" | Navigates to `upload.php` | — |
| HOME-07 | Placeholder slides shown | No photos in DB | 3 SnapWall preview slides shown (not "Atrium" text) | — |

---

## 3. Auth — Register

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| REG-01 | Successful registration | Open register tab; fill valid name/email/password; submit | JSON `ok: true`; modal closes | — |
| REG-02 | Duplicate email rejected | Register with an already-used email | JSON `ok: false`; "email already registered" | — |
| REG-03 | Weak password rejected | Submit password shorter than 8 chars | JSON `ok: false`; validation error | — |
| REG-04 | CSRF missing rejected | Remove `X-CSRF-Token` header; submit | 403 JSON response | — |

---

## 4. Auth — Login

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| LOG-01 | Valid credentials login | Submit correct email + password | Session started; logged-in state shown | — |
| LOG-02 | Wrong password rejected | Submit wrong password | JSON `ok: false`; "invalid credentials" | — |
| LOG-03 | Inactive user blocked | Set `users.status = 'inactive'`; attempt login | JSON `ok: false`; "account inactive" | — |
| LOG-04 | Unknown email rejected | Submit email not in DB | JSON `ok: false`; "invalid credentials" (no user enumeration) | — |

---

## 5. Auth — Password Reset

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| RST-01 | Reset request accepted | Enter registered email; submit | JSON `ok: true`; local token shown (`APP_ENV=local`) | — |
| RST-02 | Unknown email silent | Enter unknown email; submit | JSON `ok: true` (no user enumeration) | — |
| RST-03 | Valid token redeems | Use token from RST-01; submit new password | Password updated; session started | — |
| RST-04 | Expired token rejected | Manually set `expires_at` to past; submit | JSON `ok: false`; "token expired or invalid" | — |

---

## 6. Upload Page

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| UPL-01 | Dropzone renders | Open `upload.php` | Dropzone visible; accepted types shown | — |
| UPL-02 | Photo preview on select | Select 2 valid photos | 2 preview tiles shown with names | — |
| UPL-03 | Successful upload | Fill name, select photos, consent, submit | Success panel with thumbnails shown | — |
| UPL-04 | Too many photos | Select more than `max_photos_per_upload` | Validation error shown | — |
| UPL-05 | Oversized file rejected | Select a file > `max_file_size_mb` | Error on that tile | — |
| UPL-06 | Guest blocked when guest uploads off | Set `allow_guest_uploads = 0`; visit as guest | Blocked message shown | — |
| UPL-07 | Returning visitor recognised | Re-visit from same browser | "Welcome Back" banner shown | — |

---

## 7. Slideshow

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| SLD-01 | Slideshow loads | Open `slideshow.php` | HUD visible; stage ready | — |
| SLD-02 | Photos cycle automatically | ≥ 2 active photos in DB | Slides advance automatically | — |
| SLD-03 | Fullscreen toggle | Click Fullscreen button or press `F` | Browser enters/exits fullscreen | — |
| SLD-04 | Pause / resume | Click Pause button | Slides stop; click again to resume | — |
| SLD-05 | Prev / Next manual | Click Prev / Next | Slides navigate correctly | — |
| SLD-06 | New uploads appear | Upload while slideshow open | New photo appears within ~10 s | — |

---

## 8. Admin Panel

| ID | Test Case | Steps | Expected | Actual |
|---|---|---|---|---|
| ADM-01 | Admin-only access | Browse to `admin.php` as guest | Redirected to home with "access restricted" | — |
| ADM-02 | KPI strip loads | Open admin panel | Photos / Users / Visitors / Status cards show values | — |
| ADM-03 | Toggle slideshow on/off | Flip switch; save | `slideshow_enabled` changes in DB; status updates | — |
| ADM-04 | Toggle user active/inactive | Click toggle on a user row | User status changes; can no longer log in if inactive | — |
| ADM-05 | Toggle photo active/inactive | Click toggle on a photo | Photo removed from / added to live slideshow | — |
| ADM-06 | Settings saved | Change slide duration; save | New duration reflected on slideshow | — |
