# Deploy Plane Community Edition on Railway

Plane Community Edition: open-source project management, self-hosted

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/plane-community-edition)

## About

Plane is an open-source project management tool. It has work items, cycles, modules, pages, intake and estimates, plus a REST API and webhooks. This template runs Plane Community Edition, the free AGPL-3.0 edition, with no user limit.

This template runs Plane's official Docker Compose setup on Railway, one service per container. It uses Plane's own pinned images for the app, the API, the background jobs, live editing, the admin pages and public pages. Postgres, Valkey, RabbitMQ and file storage come from the same setup, each with a Railway volume. Every password is generated when you deploy, so there is nothing to fill in. The services talk over Railway's private network, and only the proxy is public. You get one HTTPS address, and you create the admin account on it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| plane-minio | `pgsty/silo:RELEASE.2026-09-16T00-00-00Z` | Database |
| beat-worker | `makeplane/plane-backend:v1.4.3` | Worker |
| live | `makeplane/plane-live:v1.4.3` | Worker |
| api | `makeplane/plane-backend:v1.4.3` | Worker |
| web | `makeplane/plane-frontend:v1.4.3` | Worker |
| worker | `makeplane/plane-backend:v1.4.3` | Worker |
| admin | `makeplane/plane-admin:v1.4.3` | Worker |
| plane-db | `postgres:15.7-alpine` | Database |
| plane-redis | `valkey/valkey:7.2.11-alpine` | Database |
| space | `makeplane/plane-space:v1.4.3` | Worker |
| plane-mq | `rabbitmq:3.13.6-management-alpine` | Database |
| proxy | [Ntelikatos/plane-railway](https://github.com/Ntelikatos/plane-railway) (root: proxy) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MINIO_ROOT_USER` | plane-minio | (secret) | File storage access key. Railway creates it when you deploy |
| `S3_ENDPOINT_URL` | plane-minio | - | Address the Plane services use to reach file storage |
| `MINIO_ROOT_PASSWORD` | plane-minio | (secret) | File storage secret key. Railway creates it when you deploy |
| `WEB_URL` | beat-worker | - | Same as WEB_URL on api |
| `AMQP_URL` | beat-worker | - | Same as AMQP_URL on api |
| `REDIS_URL` | beat-worker | - | Same as REDIS_URL on api |
| `USE_MINIO` | beat-worker | - | Same as USE_MINIO on api |
| `SECRET_KEY` | beat-worker | (secret) | Same as SECRET_KEY on api |
| `DATABASE_URL` | beat-worker | - | Same as DATABASE_URL on api |
| `AWS_ACCESS_KEY_ID` | beat-worker | - | Same as AWS_ACCESS_KEY_ID on api |
| `AWS_S3_BUCKET_NAME` | beat-worker | - | Same as AWS_S3_BUCKET_NAME on api |
| `MINIO_ENDPOINT_SSL` | beat-worker | - | Same as MINIO_ENDPOINT_SSL on api |
| `AWS_S3_ENDPOINT_URL` | beat-worker | - | Same as AWS_S3_ENDPOINT_URL on api |
| `CORS_ALLOWED_ORIGINS` | beat-worker | - | Same as CORS_ALLOWED_ORIGINS on api |
| `AWS_SECRET_ACCESS_KEY` | beat-worker | (secret) | Same as AWS_SECRET_ACCESS_KEY on api |
| `LIVE_SERVER_SECRET_KEY` | beat-worker | (secret) | Same as LIVE_SERVER_SECRET_KEY on api |
| `PORT` | live | 3000 | Port the live service listens on |
| `REDIS_URL` | live | - | Cache address, from plane-redis |
| `API_BASE_URL` | live | - | API address on the private network |
| `LIVE_SERVER_SECRET_KEY` | live | (secret) | Same as LIVE_SERVER_SECRET_KEY on api |
| `PORT` | api | 8000 | Port the API listens on |
| `WEB_URL` | api | - | Your Plane address. It follows the proxy's public domain |
| `AMQP_URL` | api | - | Queue address, from plane-mq |
| `REDIS_URL` | api | - | Cache address, from plane-redis |
| `USE_MINIO` | api | 1 | Keep uploads in the bundled file storage |
| `SECRET_KEY` | api | (secret) | Key Plane signs sessions with. Railway creates it when you deploy |
| `DATABASE_URL` | api | - | Database address, from plane-db |
| `GUNICORN_WORKERS` | api | 1 | Number of API processes. More handle more users and use more memory |
| `AWS_ACCESS_KEY_ID` | api | - | File storage access key, from plane-minio |
| `AWS_S3_BUCKET_NAME` | api | uploads | Folder for uploaded files. Plane creates it on first start |
| `MINIO_ENDPOINT_SSL` | api | 1 | Make upload links use https, as Railway serves only https |
| `AWS_S3_ENDPOINT_URL` | api | - | File storage address, from plane-minio |
| `CORS_ALLOWED_ORIGINS` | api | - | Sites allowed to call the API. Same as your Plane address |
| `AWS_SECRET_ACCESS_KEY` | api | (secret) | File storage secret key, from plane-minio |
| `LIVE_SERVER_SECRET_KEY` | api | (secret) | Key shared with the live service. Railway creates it when you deploy |
| `PORT` | web | 3000 | Port this service listens on. Railway checks its health here |
| `WEB_URL` | worker | - | Same as WEB_URL on api |
| `AMQP_URL` | worker | - | Same as AMQP_URL on api |
| `REDIS_URL` | worker | - | Same as REDIS_URL on api |
| `USE_MINIO` | worker | - | Same as USE_MINIO on api |
| `SECRET_KEY` | worker | (secret) | Same as SECRET_KEY on api |
| `DATABASE_URL` | worker | - | Same as DATABASE_URL on api |
| `AWS_ACCESS_KEY_ID` | worker | - | Same as AWS_ACCESS_KEY_ID on api |
| `AWS_S3_BUCKET_NAME` | worker | - | Same as AWS_S3_BUCKET_NAME on api |
| `MINIO_ENDPOINT_SSL` | worker | - | Same as MINIO_ENDPOINT_SSL on api |
| `WORKER_CONCURRENCY` | worker | 2 | Number of background job processes. More run more jobs at once and use more memory |
| `AWS_S3_ENDPOINT_URL` | worker | - | Same as AWS_S3_ENDPOINT_URL on api |
| `CORS_ALLOWED_ORIGINS` | worker | - | Same as CORS_ALLOWED_ORIGINS on api |
| `AWS_SECRET_ACCESS_KEY` | worker | (secret) | Same as AWS_SECRET_ACCESS_KEY on api |
| `LIVE_SERVER_SECRET_KEY` | worker | (secret) | Same as LIVE_SERVER_SECRET_KEY on api |
| `PORT` | admin | 3000 | Port this service listens on. Railway checks its health here |
| `POSTGRES_DB` | plane-db | plane | Database name |
| `DATABASE_URL` | plane-db | - | Address the Plane services use to reach the database |
| `POSTGRES_USER` | plane-db | (secret) | Database user name |
| `POSTGRES_PASSWORD` | plane-db | (secret) | Database password. Railway creates it when you deploy |
| `REDIS_URL` | plane-redis | - | Address the Plane services use to reach the cache |
| `VALKEY_PASSWORD` | plane-redis | (secret) | Cache password. Railway creates it when you deploy |
| `PORT` | space | 3000 | Port this service listens on. Railway checks its health here |
| `AMQP_URL` | plane-mq | - | Address the Plane services use to reach the queue |
| `RABBITMQ_NODENAME` | plane-mq | rabbit@localhost | Fixed name, so queued jobs survive a redeploy |
| `RABBITMQ_DEFAULT_PASS` | plane-mq | - | Queue password. Railway creates it when you deploy |
| `RABBITMQ_DEFAULT_USER` | plane-mq | (secret) | Queue user name |
| `RABBITMQ_DEFAULT_VHOST` | plane-mq | plane | Queue namespace for Plane |
| `PORT` | proxy | 80 | Port the proxy listens on. Your public domain points here |
| `API_HOST` | proxy | - | Private address of api |
| `WEB_HOST` | proxy | - | Private address of web |
| `LIVE_HOST` | proxy | - | Private address of live |
| `ADMIN_HOST` | proxy | - | Private address of admin |
| `MINIO_HOST` | proxy | - | Private address of plane-minio |
| `SPACE_HOST` | proxy | - | Private address of space |
| `BUCKET_NAME` | proxy | - | Folder for uploaded files, from api |

## Configuration

- **Start command:** `/usr/bin/docker-entrypoint.sh server /export --console-address ":9090"`
- **Volume:** `/export`
- **Start command:** `./bin/docker-entrypoint-beat.sh`
- **Healthcheck:** `/live/health`
- **Start command:** `./bin/docker-entrypoint-api.sh`
- **Healthcheck:** `/`
- **Start command:** `/bin/sh -c 'python manage.py wait_for_db && python manage.py wait_for_migrations && exec celery -A plane worker -l info --concurrency "$WORKER_CONCURRENCY"'`
- **Start command:** `docker-entrypoint.sh postgres -c max_connections=1000`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh valkey-server --requirepass "$VALKEY_PASSWORD"'`
- **Volume:** `/data`
- **Healthcheck:** `/spaces/`
- **Volume:** `/var/lib/rabbitmq`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** TypeScript, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/plane-community-edition)
