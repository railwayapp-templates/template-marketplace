# Deploy Paperless-ngx on Railway

Paperless-ngx with Postgres 18, Valkey, Gotenberg, Tika and OCR

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperless-ngx-7)

## About

Five services, wired together over Railway's private network: Paperless-ngx (web UI, consumer, OCR), Postgres 18, password-protected Valkey, and Gotenberg plus Tika for Office documents and emails.

Each component runs as its own service with health checks. Only Paperless has a public domain; Postgres, Valkey, Gotenberg and Tika stay private. Paperless keeps data, media and the consume folder on one persistent volume, and Postgres has its own volume. The admin user, admin password, secret key and database and broker passwords are generated on deploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gotenberg | [vergissberlin/railwayapp-paperless-ngx](https://github.com/vergissberlin/railwayapp-paperless-ngx) (root: /gotenberg) | Worker |
| Tika | [vergissberlin/railwayapp-paperless-ngx](https://github.com/vergissberlin/railwayapp-paperless-ngx) (root: /tika) | Worker |
| Paperless | [vergissberlin/railwayapp-paperless-ngx](https://github.com/vergissberlin/railwayapp-paperless-ngx) (root: /paperless) | Web service |
| Valkey | [vergissberlin/railwayapp-paperless-ngx](https://github.com/vergissberlin/railwayapp-paperless-ngx) (root: /valkey) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Gotenberg | 3000 | Port the service listens on. Do not change. |
| `PORT` | Tika | 9998 | Port the service listens on. Do not change. |
| `PORT` | Paperless | 8000 | Port the service listens on. Do not change. |
| `PAPERLESS_URL` | Paperless | - | Public URL of Paperless (sets ALLOWED_HOSTS, CORS and CSRF origins). Set your custom domain here if you add one. |
| `PAPERLESS_REDIS` | Paperless | - | Valkey broker URL (private network, password protected). |
| `PAPERLESS_DBHOST` | Paperless | - | Postgres host (private network). |
| `PAPERLESS_DBNAME` | Paperless | - | Postgres database name. |
| `PAPERLESS_DBPASS` | Paperless | - | Postgres password. |
| `PAPERLESS_DBPORT` | Paperless | 5432 | Postgres port. |
| `PAPERLESS_DBUSER` | Paperless | - | Postgres user. |
| `PAPERLESS_DATA_DIR` | Paperless | /usr/src/paperless/storage/data | Index, classifier and settings. Lives on the single Paperless volume. |
| `PAPERLESS_DBENGINE` | Paperless | postgresql | Database engine (postgresql). |
| `PAPERLESS_TIME_ZONE` | Paperless | UTC | Time zone, e.g. Europe/Berlin. |
| `PAPERLESS_ADMIN_USER` | Paperless | (secret) | Username of the admin user created on first start. |
| `PAPERLESS_MEDIA_ROOT` | Paperless | /usr/src/paperless/storage/media | Original documents, archive PDFs and thumbnails. Lives on the single Paperless volume. |
| `PAPERLESS_SECRET_KEY` | Paperless | (secret) | Generated Django secret key (required since Paperless v3). Keep it stable, changing it logs everyone out. |
| `PAPERLESS_OCR_LANGUAGE` | Paperless | eng | OCR language(s), e.g. eng or deu+eng. Extra languages also need PAPERLESS_OCR_LANGUAGES. |
| `PAPERLESS_TASK_WORKERS` | Paperless | 1 | Parallel consume workers (1 keeps memory low). |
| `PAPERLESS_TIKA_ENABLED` | Paperless | true | Enable Tika + Gotenberg for Office documents, emails and similar formats. |
| `PAPERLESS_ALLOWED_HOSTS` | Paperless | healthcheck.railway.app | Extra allowed hosts. healthcheck.railway.app is required for the Railway healthcheck. |
| `PAPERLESS_COOKIE_SECURE` | Paperless | true | Mark session and CSRF cookies Secure (Railway serves HTTPS). |
| `PAPERLESS_TIKA_ENDPOINT` | Paperless | - | Apache Tika server (private network). |
| `PAPERLESS_ADMIN_PASSWORD` | Paperless | (secret) | Generated admin password. Only used to create the admin on first start; change it in the UI afterwards. |
| `PAPERLESS_CONSUMPTION_DIR` | Paperless | /usr/src/paperless/storage/consume | Consume folder. Lives on the single Paperless volume. |
| `PAPERLESS_PROXY_SSL_HEADER` | Paperless | ["HTTP_X_FORWARDED_PROTO", "https"] | Trust the X-Forwarded-Proto header set by the Railway proxy. |
| `PAPERLESS_WEBSERVER_WORKERS` | Paperless | 1 | Web server workers (1 keeps memory low). |
| `PAPERLESS_THREADS_PER_WORKER` | Paperless | 2 | Threads per consume worker. |
| `PAPERLESS_TIKA_GOTENBERG_ENDPOINT` | Paperless | - | Gotenberg server (private network). |
| `REDIS_URL` | Valkey | - | Private URL of the Valkey broker. |
| `VALKEY_PASSWORD` | Valkey | (secret) | Generated broker password (Valkey requirepass). |
| `POSTGRES_DB` | Postgres | paperless | Database created on first start (used by Paperless). |
| `DATABASE_URL` | Postgres | - | Private URL to connect to the Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | Database user (used by Paperless). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |

## Configuration

- **Healthcheck:** `/health`
- **Healthcheck:** `/version`
- **Healthcheck:** `/accounts/login/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/src/paperless/storage`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/paperless-ngx-7)
