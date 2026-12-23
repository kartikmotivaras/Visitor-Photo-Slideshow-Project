# SnapWall — Live Visitor Photo Wall

A simple, sweet, local-first web app where visitors upload photos that instantly appear on a live full-screen display — perfect for events, parties, waiting rooms, or any venue with a PC/TV on the same local network.

---

## What It Does

| Feature | Detail |
|---|---|
| **Guest upload** | Visitors enter their name, give consent, pick 1–6 photos, and upload without registering. Photos go live immediately. |
| **Returning visitors** | A cookie links return visits so previous uploads are remembered. |
| **Live slideshow** | Full-screen display, keyboard/button fullscreen toggle (`F`), auto-polls new uploads every 10 s. |
| **Admin panel** | Toggle user/visitor/photo active status, adjust slide duration, file limits, extensions, and on/off switch. |
| **Auth** | Register · Login · Logout · Password reset — modal UI, AJAX, CSRF-protected. Inactive accounts are blocked. |

---

## Tech Stack

| Layer | Choice |
|---|---|
| Runtime | PHP 8.1+ (strict types, plain PDO) |
| Database | MySQL / MariaDB via XAMPP |
| Frontend | Vanilla HTML5 · CSS3 · ES2020 JS (fetch/AJAX) — no npm, no build step |
| Server | Apache 2.4 (XAMPP) — zero Composer dependency |

---

## Quick Start (XAMPP)

### 1 — Place the project

```
C:\xampp\htdocs\Anti\
```

### 2 — Create the database

1. Start **Apache** and **MySQL** from XAMPP Control Panel.
2. Open **phpMyAdmin**: `http://localhost/phpmyadmin`
3. Create a new database named `slideshow`, collation `utf8mb4_unicode_ci`.
4. Select it → **Import** → choose `database/schema.sql` → **Go**.

### 3 — Configure environment

```bash
copy .env.example .env
```

Open `.env` and fill in:

```ini
APP_ENV=local
APP_URL=http://localhost/Anti

DB_HOST=127.0.0.1
DB_PORT=3306
DB_NAME=slideshow
DB_USER=root
DB_PASS=          # leave blank for default XAMPP root with no password
DB_CHARSET=utf8mb4
```

### 4 — Uploads folder

The `uploads/` folder is created automatically on first use. If not, create it:

```
mkdir C:\xampp\htdocs\Anti\uploads
```

> [!NOTE]
> `uploads/` is in `.gitignore` — photos are **not** committed to version control.

### 5 — Open the app

```
http://localhost/Anti/
```

| Page | URL |
|---|---|
| Home | `http://localhost/Anti/` |
| Upload | `http://localhost/Anti/upload.php` |
| Slideshow | `http://localhost/Anti/slideshow.php` |
| Admin | `http://localhost/Anti/admin.php` |

---

## Make Yourself Admin

After registering, run this in phpMyAdmin or MySQL CLI:

```sql
UPDATE users SET role = 'admin' WHERE email = 'your@email.com';
```

---

## Project Structure

```
Anti/
├── index.php                  # Home page
├── upload.php                 # Upload page
├── slideshow.php              # Fullscreen slideshow
├── admin.php                  # Admin console
├── api/                       # AJAX endpoints
│   ├── auth.php
│   ├── upload.php
│   ├── admin.php
│   └── slideshow_feed.php
├── assets/css/main.css        # All styles
├── assets/js/                 # App scripts
├── config/                    # DB + env config
├── includes/                  # Auth helpers, partials
├── database/schema.sql        # DB schema + seed
└── uploads/                   # Uploaded photos (gitignored)
```
