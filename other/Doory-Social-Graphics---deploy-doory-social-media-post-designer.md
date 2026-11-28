# Deploy Doory Social Graphics on Railway

Design social posts and stories with your team, export PNG or MP4

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-doory-social-media-post-designer)

## About

This template deploys Doory, an open-source browser design editor, as a single service on Railway with a Postgres 18 database beside it.

Doory is an open source browser design editor (upstream github.com/shaongitbd/doory, Attribution Assurance License) for social posts and stories, exporting PNG, JPG, MP4, WebM and GIF.

Railway handles TLS, the public domain, restarts and the database. Co-editing and share-link comments run on the same domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Doory | `ghcr.io/onepush-dev/doory:0.2.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Doory | 8080 | Port nginx listens on and Railway routes to (8080). |
| `SITE_URL` | Doory | - | Public HTTPS address of Doory, used in emails, CSRF checks and export URLs. |
| `CACHE_URL` | Doory | dbcache://doory_cache | Shared cache for all workers, stored in Postgres (dbcache). |
| `EMAIL_URL` | Doory | consolemail:// | SMTP server for emails; consolemail:// prints them to the log. |
| `LOG_LEVEL` | Doory | INFO | Log level of every Doory process. |
| `MEDIA_ROOT` | Doory | /app/media | Uploads, fonts, audio and models; on the /app/media volume. |
| `NUM_PROXIES` | Doory | 1 | Proxies in front of the API for rate limiting (the bundled nginx). |
| `DATABASE_URL` | Doory | - | Postgres connection string, referenced from the Postgres service. |
| `SECURE_COOKIES` | Doory | true | Send session and CSRF cookies over HTTPS only. |
| `WEB_CONCURRENCY` | Doory | 2 | Gunicorn API workers (2). |
| `DOORY_SYNC_AUDIO` | Doory | true | Install the bundled CC0 music loops and sound effects. |
| `DOORY_SYNC_FONTS` | Doory | true | Download the 100 most popular OFL fonts once on first start. |
| `DJANGO_SECRET_KEY` | Doory | (secret) | Django secret key, generated per deploy. Changing it signs everyone out and revokes MCP tokens. |
| `DOORY_ADMIN_EMAIL` | Doory | admin@example.com | Email of the admin account created on first start. |
| `DOORY_SYNC_ELEMENTS` | Doory | false | Install the 27k-element icon/illustration library on every start (off; ~130 MB). |
| `EXPORT_STORAGE_ROOT` | Doory | /app/exports | Scratch folder for server-side exports. |
| `SECURE_SSL_REDIRECT` | Doory | false | Off: Railway already forces HTTPS at the edge. |
| `CSRF_TRUSTED_ORIGINS` | Doory | - | Origins allowed to submit forms; the Railway public URL. |
| `DJANGO_ALLOWED_HOSTS` | Doory | - | Host names Django answers to: the Railway domain, localhost and Railway's healthcheck host. |
| `DOORY_ADMIN_PASSWORD` | Doory | (secret) | Password of the first admin account, generated per deploy. Only used when the account is created. |
| `DOORY_SEED_TEMPLATES` | Doory | true | Add the ten starter design templates (add-only). |
| `EXPORT_RENDER_PAGE_URL` | Doory | http://127.0.0.1:8080/render.html | Headless render page used by server-side image export (local nginx). |
| `POSTGRES_DB` | Postgres | railway | Database created on first start (railway). |
| `DATABASE_URL` | Postgres | - | Private connection string other services reference. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name (postgres). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated per deploy. |

## Configuration

- **Healthcheck:** `/api/v1/health/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/media`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-doory-social-media-post-designer)
