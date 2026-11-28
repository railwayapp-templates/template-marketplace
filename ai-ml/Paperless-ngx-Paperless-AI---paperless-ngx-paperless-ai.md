# Deploy Paperless-ngx + Paperless-AI on Railway

Document manager with OCR plus AI auto-tagging, pre-wired and tested.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperless-ngx-paperless-ai)

## About

Paperless-ngx turns your paper pile into a searchable archive: scan or upload a document and it OCRs, files and indexes it. Paperless-AI sits next to it and uses the AI model of your choice to give every new document a title, tags, a correspondent and a document type automatically.

This template deploys four services that are already wired together over Railway's private network: Paperless-ngx (web app plus its background worker), Paperless-AI, Postgres and Redis. Versions are pinned (Paperless-ngx 3.5.1, Paperless-AI 4.5.1 CPU build) and the whole stack was test-deployed before publishing. Secrets are generated at deploy time, so nothing is shared between deployments. Paperless keeps all documents on its own volume, and Paperless-AI keeps its settings on a second volume. Paperless-AI talks to Paperless over the private network only.

**After you deploy (about 5 minutes):**
1. Open the Paperless-ngx URL. Log in as `admin` with the password in the paperless-ngx service's `PAPERLESS_ADMIN_PASSWORD` variable, then change it.
2. In Paperless, open your profile and create an API token.
3. Open the Paperless-AI URL right away and finish its setup wizard (create its login, paste the API token, pick an AI provider). Do this first, because the wizard is open to anyone until it's done. The Paperless API URL is already filled in for you.
4. Upload a document and watch it get tagged.

**Cost:** about $5 to $15 a month on Railway for light personal use (Paperless idles around 650 MB of memory with the worker counts set to 1), plus whatever your AI provider charges per document. Using a local or cheap model keeps that close to zero.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| paperless-ai | `clusterzx/paperless-ai:4.5.1-cpu` | Web service |
| paperless-ngx | `ghcr.io/paperless-ngx/paperless-ngx:3.5.1` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | paperless-ai | 3000 | Port Paperless-AI listens on. Leave as 3000. |
| `PAPERLESS_API_URL` | paperless-ai | - | Private address of the Paperless API. Pre-wired, no change needed. |
| `PORT` | paperless-ngx | 8000 | Port Paperless listens on. Leave as 8000. |
| `PAPERLESS_URL` | paperless-ngx | - | Public URL of Paperless. Filled in automatically. |
| `PAPERLESS_REDIS` | paperless-ngx | - | Redis connection, pre-wired to the Redis service. |
| `PAPERLESS_DBHOST` | paperless-ngx | - | Postgres host, pre-wired. |
| `PAPERLESS_DBNAME` | paperless-ngx | - | Postgres database name, pre-wired. |
| `PAPERLESS_DBPASS` | paperless-ngx | - | Postgres password, pre-wired. |
| `PAPERLESS_DBPORT` | paperless-ngx | - | Postgres port, pre-wired. |
| `PAPERLESS_DBUSER` | paperless-ngx | - | Postgres user, pre-wired. |
| `PAPERLESS_DATA_DIR` | paperless-ngx | /data/data | Data folder on the volume. |
| `PAPERLESS_BIND_ADDR` | paperless-ngx | 0.0.0.0 | Address the web server binds to. |
| `PAPERLESS_ADMIN_USER` | paperless-ngx | (secret) | Username of the first admin account. |
| `PAPERLESS_MEDIA_ROOT` | paperless-ngx | /data/media | Document storage folder on the volume. |
| `PAPERLESS_SECRET_KEY` | paperless-ngx | (secret) | Django secret key. Generated for you. |
| `PAPERLESS_OCR_LANGUAGE` | paperless-ngx | eng | OCR language code, e.g. eng, deu, eng+fra. |
| `PAPERLESS_TASK_WORKERS` | paperless-ngx | 1 | Background task workers. 1 keeps memory low. |
| `PAPERLESS_ALLOWED_HOSTS` | paperless-ngx | - | Hosts Paperless accepts. Needed for the healthcheck and Paperless-AI. |
| `PAPERLESS_ADMIN_PASSWORD` | paperless-ngx | (secret) | Admin password. Generated; find it in Variables after deploy. |
| `PAPERLESS_CONSUMPTION_DIR` | paperless-ngx | /data/consume | Consume folder on the volume. |
| `PAPERLESS_WEBSERVER_WORKERS` | paperless-ngx | 1 | Web workers. 1 keeps memory low. |
| `POSTGRES_DB` | Postgres | railway | Default database name. |
| `DATABASE_URL` | Postgres | - | Full Postgres connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password. Generated for you. |
| `REDISHOST` | Redis | - | Redis host (private network). |
| `REDISPORT` | Redis | 6379 | Redis port. |
| `REDISUSER` | Redis | default | Redis user. |
| `REDIS_URL` | Redis | - | Full Redis connection URL. |
| `REDISPASSWORD` | Redis | (secret) | Redis password (alias). |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password. Generated for you. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Healthcheck:** `/accounts/login/`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paperless-ngx-paperless-ai)
