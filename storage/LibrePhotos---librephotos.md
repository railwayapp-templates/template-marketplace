# Deploy LibrePhotos on Railway

Self-hosted Google Photos alternative with face recognition and search

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librephotos)

## About

LibrePhotos is an open-source, self-hosted photo management service and an alternative to Google Photos. It organizes your photos and videos into a timeline, detects and groups faces, tags scenes, generates captions and lets you search your library by content, place and date, all on your own server.

LibrePhotos normally runs as several containers: a backend, a separate frontend and an nginx proxy that share the same photo and media folders. Railway volumes cannot be shared between services, so this template uses the official single-container image, where Django serves both the API and the web app. All data lives on one volume: photos, thumbnails, machine learning models, logs and caches are placed under it through environment variables. Metadata is stored in Railway Postgres. Machine learning features such as face recognition and captioning need several gigabytes of memory, so plan resources accordingly.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| librephotos-unified | `reallibrephotos/librephotos-unified:1.4.0` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB_HOST` | librephotos-unified | - | Postgres host on Railway's private network |
| `DB_NAME` | librephotos-unified | - | Database name |
| `DB_PASS` | librephotos-unified | - | Database password |
| `DB_PORT` | librephotos-unified | - | Postgres port |
| `DB_USER` | librephotos-unified | (secret) | Database user |
| `BASE_DATA` | librephotos-unified | /librephotos | Photos go to /librephotos/data and thumbnails to /librephotos/protected_media |
| `BASE_LOGS` | librephotos-unified | /librephotos/logs | Log files on the volume |
| `DB_BACKEND` | librephotos-unified | postgresql | Use the Railway Postgres service |
| `SECRET_KEY` | librephotos-unified | (secret) | Django secret key, generated randomly per deploy |
| `ADMIN_EMAIL` | librephotos-unified | - | Optional admin email |
| `ALLOW_UPLOAD` | librephotos-unified | true | Lets users upload photos from the browser |
| `ADMIN_PASSWORD` | librephotos-unified | (secret) | Admin password, also reset to this value on every start |
| `ADMIN_USERNAME` | librephotos-unified | (secret) | Admin account created on first start |
| `SERVE_FRONTEND` | librephotos-unified | true | Serve the web app from Django, required for the single-container image |
| `XDG_CACHE_HOME` | librephotos-unified | /librephotos/cache | Keeps downloaded model caches on the volume |
| `FRONTEND_BASE_URL` | librephotos-unified | - | Public URL used in links |
| `WORKER_CONCURRENCY` | librephotos-unified | 2 | Background workers for scanning and ML jobs; the default is one per CPU core, which uses a lot of memory on Railway |
| `CSRF_TRUSTED_ORIGINS` | librephotos-unified | - | Required for logins and forms over HTTPS |
| `POSTGRES_DB` | Postgres | railway | Database created on first start |
| `DATABASE_URL` | Postgres | - | Full connection string over the private network |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first start |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, 32 random letters generated per deploy |

## Configuration

- **Start command:** `sh -c "mkdir -p /librephotos/data && exec /entrypoint.sh"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/librephotos`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/librephotos)
