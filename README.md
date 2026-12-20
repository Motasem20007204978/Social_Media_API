<div dir="rtl">

# واجهة برمجية لشبكة اجتماعية

[English below](#social-media-api)

واجهة REST لشبكة اجتماعية صغيرة: حسابات وتسجيل اجتماعي ومنشورات وتعليقات وإعجابات ومتابعة وحظر، مع إشعارات ومحادثة فورية عبر WebSocket. مبنية بـ Django REST Framework وتعمل كحزمة Docker Compose.

## الميزات

- **الحسابات:** تسجيل بالبريد مع رابط تفعيل، ودخول بـ JWT (access لمدة 5 ساعات وrefresh لمدة 10 أيام)، واستعادة كلمة المرور.
- **الدخول الاجتماعي:** Google وTwitter وGitHub.
- **المنشورات:** نص حتى 500 حرف ومرفقان كحد أقصى، وتعليقات وردود، وإعجاب واحد لكل مستخدم على كل عنصر.
- **المتابعة والحظر:** من حظرتَه لا تقرأ منشوراته.
- **الإشعارات والمحادثة:** عبر WebSocket، والرسائل تُحفظ بمهمة Celery.

## التشغيل

```bash
cp .env_example .env     # عبّئ القيم
docker compose up --build
```

التوثيق التفاعلي: `http://localhost:5000/api/swagger-ui/`

## ملاحظات قبل الإنتاج

قاعدة SQLite في `settings.py` رغم أن Compose يشغّل PostgreSQL، والكاش 24 ساعة بلا إبطال. التفاصيل بالإنجليزية أدناه.

</div>

---

# Social Media API

![Python](https://img.shields.io/badge/python-3.10-blue) ![Django](https://img.shields.io/badge/django-4.1.3-092E20) ![DRF](https://img.shields.io/badge/DRF-3.13.1-red) ![PostgreSQL](https://img.shields.io/badge/postgres-compose-336791) ![Docker](https://img.shields.io/badge/docker-compose-2496ED)

REST API for a small social network: accounts with email activation and social login, posts with attachments, nested comments, likes, follow and block, live notifications and one-to-one chat over WebSockets. Built with Django REST Framework and shipped as a Docker Compose stack with background workers and monitoring.

## Features

| Area | Behaviour |
|---|---|
| **Accounts** | Register with email, then activate through an emailed link (inactive accounts are deleted daily by a scheduled task). Login returns a JWT pair (access 5 h, refresh 10 d), with refresh and logout endpoints. Password change, forgot and reset by emailed link. |
| **Social login** | Google, Twitter and GitHub OAuth (login and callback endpoints). The account keeps its `provider`. |
| **Profiles** | Picture, bio, birth date, gender. Followers, followings and block counts. Search and list users with pagination. Only the owner edits a profile. |
| **Follow and block** | Follow or unfollow a user, block or unblock a user. You cannot read the posts of a user you blocked. |
| **Posts** | Text up to 500 characters and at most 2 attachments. Feed, per-user listing, owner-only edit and delete. |
| **Comments and likes** | Comments, replies to comments, and one like per user for each post, comment or reply. |
| **Notifications** | New post, like and comment events create notifications, stored and pushed live over a WebSocket. Related notifications are removed when the object is deleted. Read ones are cleared on a schedule. |
| **Chat** | Room named `username-username`, messages sent and deleted over a WebSocket and saved by Celery. |

## Architecture

```mermaid
flowchart LR
    C[Client] -->|HTTP and WebSocket| N[Nginx]
    N --> W["Gunicorn + Uvicorn worker<br/>Django · DRF · Channels"]
    W --> DB[(PostgreSQL)]
    W <--> R[(Redis)]
    R --- CE[Celery worker]
    R --- CB[Celery Beat]
    CE --> DB
    F[Flower] --> R
    P[Prometheus] --> N
    P --> W
    P --> F
    P --> DB
```

Redis is the cache backend, the Celery broker and result backend, and the Channels layer. List and detail endpoints for users, posts and comments are cached for 24 hours with `cache_page`.

## Stack

| Layer | Technology and version |
|---|---|
| Language and runtime | Python 3.10 (`python:3.10-alpine` image) |
| Web | Django 4.1.3, Django REST Framework 3.13.1, SimpleJWT 5.2.2, Channels 4.0.0, drf-spectacular 0.24.2 |
| Background jobs | Celery 5.2.7 with Celery Beat and Flower, Redis 4.3.4 client |
| Serving | Gunicorn 20.0.0 with Uvicorn 0.20.0 workers, Nginx |
| Monitoring | django-prometheus 2.2.0, Prometheus with Nginx and Postgres exporters |
| Database | PostgreSQL (`postgres:alpine`) via psycopg2 2.9.5 (see Notes before production) |
| Infrastructure | Docker and Docker Compose, Redis (`redis:alpine`) |

## Quick start

Requirements: Docker and Docker Compose.

```bash
git clone https://github.com/Motasem20007204978/Social_Media_API.git
cd Social_Media_API
cp .env_example .env      # fill in the values below
docker compose up --build
```

| Variable | Purpose |
|---|---|
| `SECRET_KEY`, `DEBUG`, `ALLOWED_HOSTS` | Django core settings |
| `DB_NAME`, `DB_USER`, `DB_PASSWORD` | PostgreSQL |
| `REDIS_URL` | Redis host for cache, Celery and Channels |
| `EMAIL_ID`, `EMAIL_PW` | SMTP account for activation and reset emails |
| `GOOGLE_CLIENT_KEY`, `GOOGLE_CLIENT_SECRET` | Google OAuth |
| `TWITTER_CLIENT_KEY`, `TWITTER_CLIENT_SECRET` | Twitter OAuth |
| `GITHUB_CLIENT_ID`, `GITHUB_CLIENT_SECRET` | GitHub OAuth |
| `LOGIN_WITH_SOCIAL_MEDIA_PASS` | Internal password for accounts created by social login; use a long random value |
| `FLOWER_OAUTH2_KEY`, `FLOWER_OAUTH2_SECRET`, `FLOWER_OAUTH2_REDIRECT_URI` | Google OAuth login for Flower |

| Service | URL |
|---|---|
| API | http://localhost:5000/api/v1/ |
| Through Nginx | http://localhost:5050 |
| Swagger UI | http://localhost:5000/api/swagger-ui/ |
| ReDoc | http://localhost:5000/api/redoc/ |
| Admin | http://localhost:5000/api/admin/ |
| Flower | http://localhost:5555/flower |
| Prometheus | http://localhost:9090 |

Ready-made request examples for every area are in `tests/*.http` (VS Code REST Client).

## API overview

Base path `/api/v1/`. Send `Authorization: Bearer <access>` except where noted. Full schemas are in Swagger UI.

| Method and path | Description |
|---|---|
| `POST auth/register` (no auth) | Create an account, sends the activation email |
| `GET auth/user/<uuid>/<token>/activate` (no auth) | Activate the account |
| `POST auth/email/activation/reset` (no auth) | Resend the activation email |
| `POST auth/login` (no auth) | Login, returns access and refresh tokens |
| `POST auth/token/refresh` | New access token |
| `POST auth/logout` | Invalidate the refresh token |
| `POST auth/password/forgot`, `.../<uuid>/<token>/reset`, `password/change` | Password flows |
| `GET auth/{google,twitter,github}/login` and `/callback` | Social login |
| `GET users` | Search and list users (paginated) |
| `GET, PATCH, DELETE user/<username>` | Profile (owner edits) |
| `POST, DELETE following/<username>` | Follow or unfollow |
| `POST, DELETE blocking/<username>` | Block or unblock |
| `GET, POST posts/` | Feed and create a post |
| `GET, PATCH, DELETE posts/<post_id>` | Post details |
| `GET, POST posts/<post_id>/comments` | Comments, or replies when a comment id is given |
| `PATCH, DELETE posts/<post_id>/comments/<comment_or_reply_id>` | Modify a comment |
| `GET, POST, DELETE posts/likes-objects` | Likes on a post, comment or reply |
| `GET notifications/<username>` | List notifications |
| `PATCH notifications/<username>/<notif_id>` | Mark as read |
| `WS /api/notifs/me` | Live notifications |
| `WS /api/chat/<user1-user2>` | Chat room |

## Screenshots

| Swagger UI | ReDoc |
|---|---|
| ![Swagger UI](docs/screenshots/swagger.png) | ![ReDoc](docs/screenshots/redoc.png) |
| **Django admin** | **Flower** (Celery) |
| ![Django admin](docs/screenshots/admin.png) | ![Flower](docs/screenshots/flower.png) |

![Prometheus](docs/screenshots/prometheus.png)

## Project layout

```
backend/
├── social_media_project/   settings, ASGI/WSGI, Celery app and beat schedule, routing
└── apps/
    ├── auth_app/           JWT login, OAuth views, password flows, WebSocket auth
    ├── users_app/          user model, follow and block, cleanup commands
    ├── posts_app/          posts, comments, likes, attachments, notification signals
    ├── notifications_app/  model, Celery tasks, WebSocket consumer
    └── chats_app/          rooms, messages, WebSocket consumer
nginx/                      reverse proxy
monitor.yml                 Prometheus scrape config
docker-compose.yml          database, web, redis, celery, celery-beat, flower, nginx, prometheus, exporters
tests/                      .http request collections
```

## Tests

There are no automated tests yet; the `tests.py` files are almost empty. Manual request collections for each area are in `tests/*.http` (`auth`, `user_crud`, `users_control`, `post_crud`, `posts_actions`, `get_posts`) and run with the VS Code REST Client extension. Once tests exist, run them with:

```bash
docker compose exec web python manage.py test
```

## Notes before production

- `settings.py` uses SQLite; the PostgreSQL block is commented out. Enable it to match `docker-compose.yml`.
- The 24 h `cache_page` on feeds, users and comments has no invalidation, so new posts and comments can appear late.
- The Prometheus `api` job scrapes `/api/prometheus/metrics`; the app exposes `/api/prometheus`. Align them.
- The `tests.py` files are almost empty. Permission rules (block, ownership) are the first to cover.

## License

No license file is included yet, so all rights are reserved by default. Add a `LICENSE` file (for example MIT) if you want others to reuse the code.
