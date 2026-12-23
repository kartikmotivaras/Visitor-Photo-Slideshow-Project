# Architecture — SnapWall

## Stack Choice

| Concern | Choice | Why |
|---|---|---|
| **Runtime** | PHP 8.1 on XAMPP | Zero extra install steps; XAMPP bundles PHP + Apache + MySQL in one installer. |
| **Database** | MySQL via PDO | Prepared statements, SQLSTATE error codes, already bundled. No ORM needed. |
| **Frontend** | Vanilla HTML/CSS/JS | No build step, no npm, no CDN dependency — works fully offline on a closed LAN. |
| **Auth** | PHP sessions + bcrypt | Standard, well-understood; no JWT needed for a single-server local app. |
| **File storage** | Local `uploads/` served by Apache | No cloud/S3 needed; files live next to the app. |

---

## Database Tables

| Table | Purpose |
|---|---|
| `users` | Registered accounts with `role` (`admin`/`user`) and `status` (`active`/`inactive`). |
| `visitors` | Cookie-identified guests: `visitor_token_hash`, `display_name`, `last_seen_at`. |
| `visitor_access` | Per-visitor feature flags: `upload_enabled`, `slideshow_enabled`. |
| `upload_batches` | Groups files from one multi-upload. Created before any file is written (prevents race conditions). |
| `photos` | Individual uploaded files. `status` is `active`/`inactive`. Stores consent, UUID filename, file path. |
| `slideshow_settings` | Single-row settings table (`id = 1`): slide duration, file limits, allowed extensions, on/off flag. |
| `password_reset_tokens` | Single-use tokens (hashed) with `expires_at`; deleted on redemption. |

---

## Entity-Relationship Diagram

```mermaid
erDiagram
    users {
        int id PK
        string email
        string password_hash
        string role
        string status
        datetime created_at
    }

    visitors {
        int id PK
        string visitor_token_hash
        string display_name
        string status
        datetime last_seen_at
    }

    visitor_access {
        int id PK
        int visitor_id FK
        tinyint upload_enabled
        tinyint slideshow_enabled
    }

    upload_batches {
        char id PK
        int visitor_id FK
        int user_id FK
        string display_name
        int photo_count
        datetime consented_at
    }

    photos {
        int id PK
        int user_id FK
        int visitor_id FK
        char upload_batch_id FK
        string title
        string stored_filename
        string file_path
        string status
        datetime created_at
    }

    slideshow_settings {
        tinyint id PK
        string slideshow_title
        tinyint slideshow_enabled
        int slideshow_seconds
        string transition_style
        tinyint allow_guest_uploads
    }

    users ||--o{ upload_batches : "uploads as"
    visitors ||--o| visitor_access : "has"
    visitors ||--o{ upload_batches : "uploads as"
    upload_batches ||--|{ photos : "contains"
    users ||--o{ photos : "owns"
    visitors ||--o{ photos : "owns"
```

---

## Request Flow

```
Browser
  │
  ├─ GET  index.php / upload.php / slideshow.php / admin.php
  │       └─ PHP renders HTML (server-side)
  │
  └─ XHR/fetch → api/*.php
        ├─ api/auth.php        (register, login, logout, reset)
        ├─ api/upload.php      (multi-photo upload)
        ├─ api/admin.php       (settings + status toggles)
        └─ api/slideshow_feed.php (live photo polling)
```

---

## Security Decisions

| Concern | Approach |
|---|---|
| CSRF | Random token in session; sent as `X-CSRF-Token` header on all AJAX mutations |
| Passwords | `password_hash()` / `password_verify()` with `PASSWORD_BCRYPT` |
| SQL injection | 100% PDO prepared statements — zero string interpolation in queries |
| File uploads | MIME type via `finfo` + extension allowlist; UUID stored filenames |
| Visitor tokens | 32-byte CSPRNG token; SHA-256 hashed in DB |
| Session | `session_regenerate_id(true)` on login/logout; `httponly` cookie |
