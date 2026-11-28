# Deploy Paperless-ngx (Self-Hosted Document Manager) on Railway

Unofficial template: scan, OCR, tag and search documents with Paperless-ngx

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperless-ngx-self-1)

## About

Paperless-ngx is an open-source document management system. It scans, OCRs, indexes and tags your paperwork (bills, receipts, letters, contracts) so you can search the full text and stop keeping paper. This template runs the official Paperless-ngx image with Postgres and Redis, persistent storage and a working Railway healthcheck.

> **Unofficial template, not affiliated with or endorsed by the Paperless-ngx project.** Community template by Rebusque Labs. "Paperless-ngx" is used only to describe the software this template deploys.

Hosting Paperless-ngx needs three pieces: the web app (Django, plus a Celery task worker and a document consumer in the same container), a Postgres database for metadata, and Redis as the task queue. Documents, thumbnails and the search index must live on persistent storage or they vanish on redeploy. Railway allows one volume per service, so this template mounts a single volume at `/data` and points all three Paperless storage paths at it. It also allow-lists Railway's healthcheck host, so deploys are gated on the app really answering instead of failing with HTTP 400.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Paperless-ngx | `ghcr.io/paperless-ngx/paperless-ngx:3.4.2` | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Paperless-ngx | 8000 | Port the web server listens on. Railway also uses it for the healthcheck. |
| `PAPERLESS_URL` | Paperless-ngx | - | Public URL, no trailing slash. Change it if you add a custom domain. |
| `PAPERLESS_PORT` | Paperless-ngx | 8000 | Paperless web server port. Keep equal to PORT. |
| `PAPERLESS_REDIS` | Paperless-ngx | - | Redis URL used as the task broker. |
| `PAPERLESS_DBHOST` | Paperless-ngx | - | Postgres private-network host. |
| `PAPERLESS_DBNAME` | Paperless-ngx | - | Postgres database name. |
| `PAPERLESS_DBPASS` | Paperless-ngx | - | Postgres password. |
| `PAPERLESS_DBPORT` | Paperless-ngx | - | Postgres port. |
| `PAPERLESS_DBUSER` | Paperless-ngx | - | Postgres user. |
| `PAPERLESS_DATA_DIR` | Paperless-ngx | /data/data | Search index, classifier and app data, on the volume. |
| `PAPERLESS_DBENGINE` | Paperless-ngx | postgresql | Database engine. |
| `PAPERLESS_TIME_ZONE` | Paperless-ngx | UTC | Time zone (tz database name), e.g. Europe/Berlin or America/New_York. |
| `PAPERLESS_ADMIN_USER` | Paperless-ngx | (secret) | First admin username, created on first boot. |
| `PAPERLESS_MEDIA_ROOT` | Paperless-ngx | /data/media | Stored documents and thumbnails, on the volume. |
| `PAPERLESS_SECRET_KEY` | Paperless-ngx | (secret) | Django secret key, generated on deploy. Keep it secret. |
| `PAPERLESS_OCR_LANGUAGE` | Paperless-ngx | eng | OCR language codes joined with +, e.g. eng+deu. |
| `PAPERLESS_ALLOWED_HOSTS` | Paperless-ngx | healthcheck.railway.app | Lets Railway's healthcheck reach the app. Combined with the host from PAPERLESS_URL. |
| `PAPERLESS_ADMIN_PASSWORD` | Paperless-ngx | (secret) | First admin password, generated on deploy. Read it in the Variables tab and change it after first login. |
| `PAPERLESS_CONSUMPTION_DIR` | Paperless-ngx | /data/consume | Drop folder for new documents, on the volume. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/accounts/login/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/paperless-ngx-self-1)
