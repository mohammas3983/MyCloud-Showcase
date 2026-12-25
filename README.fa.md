<div dir="rtl">

<div align="center">
  <img src="docs/banner.svg" alt="معرفی پلتفرم آموزشی MyCloud" width="100%" />
  <br/><br/>
  <a href="#اعلان-حریم-خصوصی-و-کد-منبع"><img alt="Access" src="https://img.shields.io/badge/Access-Public%20Showcase%20%28No%20Source%20Code%29-0ea5e9?style=for-the-badge" /></a>
  <a href="#معماری-سیستم"><img alt="Docker" src="https://img.shields.io/badge/Docker%20Services-6-34d399?style=for-the-badge" /></a>
  <p><a href="README.md">English Documentation</a> | <strong>نسخه فارسی</strong></p>
</div>

---
## اعلان حریم خصوصی و کد منبع

> این مخزن یک **معرفی عمومی (Showcase)** است و شامل **هیچ کد منبعی**، **هیچ کلید محرمانه‌ای** و **هیچ داده کاربری** نیست. کد منبع اصلی به‌صورت خصوصی نگهداری می‌شود.

## فهرست مطالب

- [خلاصه مدیریتی و بیان مسئله](#خلاصه-مدیریتی-و-بیان-مسئله)
- [معماری سیستم](#معماری-سیستم)
- [سرویس‌های داکر و پشته فنی](#سرویس‌های-داکر-و-پشته-فنی)
- [متغیرهای محیطی (بدون مقدار)](#متغیرهای-محیطی-بدون-مقدار)
- [گالری بصری](#گالری-بصری)
- [فهرست فایل‌ها (SHA-256)](#فهرست-فایل‌ها-sha-256)

## خلاصه مدیریتی و بیان مسئله

**MyCloud** یک پلتفرم مدیریت یادگیری (LMS) و ارائه محتوای ویدیویی خودمیزبان است که برای ارائه دوره‌های آنلاین، مدیریت زیرنویس/رسانه، پشتیبان‌گیری خودکار و اتوماسیون مرورگر در بستر Docker Compose و Nginx طراحی شده است.

## معماری سیستم

<div align="center">
  <img src="docs/architecture.svg" alt="معماری کانتینری MyCloud" width="100%" />
</div>

```mermaid
flowchart LR
    Client["کاربر وب"] --> Nginx["Nginx Edge (nginx:alpine)"]
    Nginx -->|"/api/*"| Backend["بک‌اند جنگو (mycloud_backend)"]
    Nginx -->|"فایل‌های استاتیک"| Dist["Volume: frontend_dist"]
    Backend --> DB[("PostgreSQL 16")]
    Backend --> Backup["backup_worker"]
    Backend --> Browser["browser_worker"]
```

## سرویس‌های داکر و پشته فنی

| سرویس | ایمیج / نقش | Volumeهای ماندگار |
| :--- | :--- | :--- |
| `nginx` | `nginx:alpine` — پروکسی معکوس و سرو فایل‌های استاتیک | `static_volume`, `media_volume`, `frontend_dist` |
| `backend` | `sadeghghasemi2005/mycloud-backend:latest` — هسته API جنگو | `static_volume`, `media_volume` |
| `db` | `postgres:16` — پایگاه‌داده اصلی | `postgres_data` |
| `backup_worker` | بکاپ‌گیری زمان‌بندی‌شده | `backup_data` |
| `browser_worker` | `mycloud-browser-worker:latest` — ورکر اتوماسیون | `ai_browser_data` |
| `frontend_builder` | بیلد استاتیک فرانت‌اند | `frontend_dist` |

## متغیرهای محیطی (بدون مقدار)

- **هسته و امنیت**: `DEBUG`, `SECRET_KEY`, `ENABLE_HTTPS_SECURITY`, `ALLOWED_HOSTS`, `CSRF_TRUSTED_ORIGINS`, `CORS_ALLOWED_ORIGINS`, `FRONTEND_BASE_URL`
- **HSTS**: `SECURE_HSTS_SECONDS`, `SECURE_HSTS_INCLUDE_SUBDOMAINS`, `SECURE_HSTS_PRELOAD`
- **دیتابیس**: `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST`, `DB_PORT`
- **ایمیل**: `EMAIL_HOST`, `EMAIL_PORT`, `EMAIL_HOST_USER`, `EMAIL_HOST_PASSWORD`, `EMAIL_USE_TLS`, `EMAIL_USE_SSL`, `DEFAULT_FROM_EMAIL`

## گالری بصری

<div align="center">
  <img src="docs/ui-overview.svg" alt="نمای ماژول‌های MyCloud" width="100%" />
</div>

## فهرست فایل‌ها (SHA-256)

| File | Size (Bytes) | SHA-256 (8-char) |
| :--- | ---: | :---: |
| `.gitignore` | 600 | `33088d94` |
| `docs/architecture.svg` | 5,103 | `db4d027c` |
| `docs/banner.svg` | 3,247 | `d95d9131` |
| `docs/ui-overview.svg` | 3,970 | `050b10d6` |
| `LICENSE` | 1,116 | `e2ac7042` |

---

## مجوز و نویسنده

منتشرشده تحت [مجوز MIT](LICENSE).

**محمدصادق قاسمی** — مهندسی برق و کامپیوتر، دانشگاه صنعتی اصفهان (IUT) — [@mohammas3983](https://github.com/mohammas3983)

</div>
