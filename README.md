<div align="center">
  <img src="docs/banner.svg" alt="MyCloud Learning & Media Platform Showcase" width="100%" />
  <br/><br/>
  <a href="#privacy--source-code-notice"><img alt="Access" src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-0ea5e9?style=for-the-badge" /></a>
  <a href="#architecture"><img alt="Docker" src="https://img.shields.io/badge/Docker%20Services-6-34d399?style=for-the-badge" /></a>
  <a href="#visual-gallery"><img alt="Visuals" src="https://img.shields.io/badge/Visual%20Assets-3-a78bfa?style=for-the-badge" /></a>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
</div>

---
## Privacy & Source Code Notice

> This repository is a **public visual showcase** containing **zero source code**, **zero secrets**, and **zero user/student PII**. Production source code is maintained privately in `mycloud-backend` and `mycloud-campus-learn`.

## Table of Contents

- [Executive Summary & Problem Statement](#executive-summary--problem-statement)
- [Architecture](#architecture)
- [Production Services & Stack](#production-services--stack)
- [Environment Configuration (Redacted)](#environment-configuration-redacted)
- [Visual Gallery](#visual-gallery)
- [File Inventory (SHA-256)](#file-inventory-sha-256)
- [License & Author](#license--author)

## Executive Summary & Problem Statement

**MyCloud** is a self-hosted learning management and media delivery platform built to serve online courses, video/subtitle workflows, automated database backups, and browser-worker automation behind an Nginx TLS edge proxy.

- **Backend**: Django + Django REST Framework (`mycloud_backend`, `core`, `course_images`, `media`, `backups`)
- **Frontend**: Node.js / React / Vite static bundle built via `frontend_builder` and served by Nginx
- **Database & Storage**: PostgreSQL 16 (`postgres_data`), `backup_data`, `static_volume`, `media_volume`, `ai_browser_data`

## Architecture

<div align="center">
  <img src="docs/architecture.svg" alt="MyCloud Production Container Architecture" width="100%" />
</div>

```mermaid
flowchart LR
    Client["Web Client / Student"] --> Nginx["Nginx Edge (nginx:alpine)"]
    Nginx -->|"/api/*"| Backend["Django Backend (mycloud_backend)"]
    Nginx -->|"Static Assets"| Dist["frontend_dist Volume"]
    Backend --> DB[("PostgreSQL 16")]
    Backend --> Backup["backup_worker"]
    Backend --> Browser["browser_worker"]
```

## Production Services & Stack

| Service | Image / Role | Persistent Volumes |
| :--- | :--- | :--- |
| `nginx` | `nginx:alpine` — TLS termination, reverse proxy, static/media serving | `static_volume`, `media_volume`, `frontend_dist` |
| `backend` | `sadeghghasemi2005/mycloud-backend:latest` — Core Django API & admin | `static_volume`, `media_volume` |
| `db` | `postgres:16` — Primary relational database | `postgres_data` |
| `backup_worker` | `sadeghghasemi2005/mycloud-backend:latest` — Scheduled backup jobs | `backup_data` |
| `browser_worker` | `mycloud-browser-worker:latest` — Headless automation worker | `ai_browser_data` |
| `frontend_builder` | `sadeghghasemi2005/mycloud-frontend-builder:latest` — Asset builder | `frontend_dist` |

## Environment Configuration (Redacted)

All runtime secrets are injected via `.env.production` (never committed). Variable names verified from production manifest:

| Category | Variable Names |
| :--- | :--- |
| Core & Security | `DEBUG`, `SECRET_KEY`, `ENABLE_HTTPS_SECURITY`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `CORS_ALLOWED_ORIGINS`, `FRONTEND_BASE_URL` |
| HSTS & TLS | `SECURE_HSTS_SECONDS`, `SECURE_HSTS_INCLUDE_SUBDOMAINS`, `SECURE_HSTS_PRELOAD` |
| Database | `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT` |
| Email & Verification | `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_USE_TLS`, `EMAIL_USE_SSL`, `EMAIL_TIMEOUT`, `DEFAULT_FROM_EMAIL`, `EMAIL_VERIFICATION_MAX_AGE`, `EMAIL_SETUP_TOKEN_MAX_AGE`, `EMAIL_VERIFICATION_RESEND_COOLDOWN` |

## Visual Gallery

<div align="center">
  <img src="docs/ui-overview.svg" alt="MyCloud Functional Modules Overview" width="100%" />
</div>

## File Inventory (SHA-256)

| File | Size (Bytes) | SHA-256 (8-char) |
| :--- | ---: | :---: |
| `.gitignore` | 600 | `33088d94` |
| `docs/architecture.svg` | 5,103 | `db4d027c` |
| `docs/banner.svg` | 3,247 | `d95d9131` |
| `docs/ui-overview.svg` | 3,970 | `050b10d6` |
| `LICENSE` | 1,116 | `e2ac7042` |

---

## License & Author

Licensed under the [MIT License](LICENSE).

**MohammadSadegh Ghasemi** — Electrical & Computer Engineering, Isfahan University of Technology (IUT) — [@mohammas3983](https://github.com/mohammas3983)
