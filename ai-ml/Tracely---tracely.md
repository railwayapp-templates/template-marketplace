# Deploy Tracely on Railway

Trace-native CI/CD for AI agents: grade traces, cluster failures, gate PRs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tracely)

## About

Tracely is open-source, trace-native CI/CD for AI agents. It collects your agents' production traces, scores them with evaluators, groups failures into clusters, freezes failing conversations into replayable regression tests, and blocks pull requests that make an agent worse.

Tracely runs six services and a storage bucket: the API, a background worker, the web UI, Postgres with pgvector, ClickHouse for trace events, Redis as the job queue, and a Railway Bucket for raw events. This template wires them together over Railway's private network. Only the web UI and the API are public: the UI asks for a login, and the API needs a login session or an ingest key. The first account you create owns the workspace, and later users join by invite. Database migrations run automatically when the API starts, and the worker waits for them to finish.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/clickhouse/clickhouse) | Database |
| Postgres | `pgvector/pgvector:0.8.7-pg17` | Database |
| Redis | `redis:8.12` | Database |
| worker | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/tracely/backend) | Worker |
| backend | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/tracely/backend) | Web service |
| frontend | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/tracely/frontend) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | ClickHouse | 8123 | HTTP port |
| `CLICKHOUSE_DB` | ClickHouse | tracely | Database Tracely uses |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_IMAGE_TAG` | ClickHouse | - | ClickHouse version. Empty = newest LTS tested with this template |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |
| `AUTH_MODE` | worker | - | Same as on backend (auto-configured) |
| `REDIS_URL` | worker | - | Same as on backend (auto-configured) |
| `S3_BUCKET` | worker | - | Same as on backend (auto-configured) |
| `S3_REGION` | worker | - | Same as on backend (auto-configured) |
| `CELERY_BEAT` | worker | true | Run the scheduler (monitors, self-check, cleanup) in this worker. Keep exactly one worker with beat |
| `CELERY_POOL` | worker | solo | Celery pool: solo, threads or prefork |
| `TRACELY_ENV` | worker | - | Same as on backend (auto-configured) |
| `TRACELY_REF` | worker | - | Same as on backend |
| `APP_BASE_URL` | worker | - | Same as on backend (auto-configured) |
| `DATABASE_URL` | worker | - | Same as on backend (auto-configured) |
| `TRACELY_ROLE` | worker | worker | worker: Celery worker |
| `SESSION_SECRET` | worker | (secret) | Same as on backend (auto-configured) |
| `CLICKHOUSE_HOST` | worker | - | Same as on backend (auto-configured) |
| `CLICKHOUSE_PORT` | worker | - | Same as on backend (auto-configured) |
| `CLICKHOUSE_USER` | worker | (secret) | Same as on backend (auto-configured) |
| `FRONTEND_ORIGIN` | worker | - | Same as on backend (auto-configured) |
| `S3_ENDPOINT_URL` | worker | - | Same as on backend (auto-configured) |
| `INTERNAL_API_URL` | worker | - | API on the private network (auto-configured) |
| `S3_ACCESS_KEY_ID` | worker | - | Same as on backend (auto-configured) |
| `CELERY_CONCURRENCY` | worker | 1 | Celery concurrency; raise with prefork when ingest volume grows |
| `OPENROUTER_API_KEY` | worker | (secret) | Same as on backend |
| `CLICKHOUSE_DATABASE` | worker | - | Same as on backend (auto-configured) |
| `CLICKHOUSE_PASSWORD` | worker | (secret) | Same as on backend (auto-configured) |
| `ALEMBIC_DATABASE_URL` | worker | - | Same as on backend (auto-configured) |
| `S3_SECRET_ACCESS_KEY` | worker | (secret) | Same as on backend (auto-configured) |
| `SECRETS_ENCRYPTION_KEY` | worker | (secret) | Same as on backend; the worker decrypts what the API encrypts (auto-configured) |
| `CLICKHOUSE_ASYNC_INSERT` | worker | - | Same as on backend (auto-configured) |
| `PORT` | backend | 8000 | API port |
| `AUTH_MODE` | backend | local | Email and password login. The first user creates the workspace; others join by invite |
| `REDIS_URL` | backend | - | Celery broker (auto-configured) |
| `S3_BUCKET` | backend | - | Railway Bucket name (auto-configured) |
| `S3_REGION` | backend | - | Railway Bucket region (auto-configured) |
| `EMAIL_FROM` | backend | Tracely <onboarding@resend.dev> | Sender for invite emails |
| `TRACELY_ENV` | backend | prod | prod: no well-known dev ingest key, login required |
| `TRACELY_REF` | backend | - | Tracely commit to build (a SHA from github.com/jwuthri-cloud/tracely-ai). Empty = the commit tested with this template. Set the same value on worker and frontend |
| `APP_BASE_URL` | backend | - | Public UI address, used in invite and alert links (auto-configured) |
| `DATABASE_URL` | backend | - | Postgres for the app (auto-configured) |
| `TRACELY_ROLE` | backend | api | api: run migrations, then serve the API |
| `RESEND_API_KEY` | backend | (secret) | Optional resend.com key to email team invites. Without it, invites are copyable links |
| `SESSION_SECRET` | backend | (secret) | Signs login sessions (generated) |
| `CLICKHOUSE_HOST` | backend | - | ClickHouse host (auto-configured) |
| `CLICKHOUSE_PORT` | backend | - | ClickHouse HTTP port (auto-configured) |
| `CLICKHOUSE_USER` | backend | (secret) | ClickHouse user (auto-configured) |
| `FRONTEND_ORIGIN` | backend | - | Allowed browser origin (auto-configured) |
| `S3_ENDPOINT_URL` | backend | - | Railway Bucket S3 endpoint (auto-configured) |
| `INTERNAL_API_URL` | backend | http://localhost:8000 | Where server-side jobs call the API (same container) |
| `S3_ACCESS_KEY_ID` | backend | - | Railway Bucket access key (auto-configured) |
| `OPENROUTER_API_KEY` | backend | (secret) | Optional server-wide OpenRouter key. Normally each workspace adds its own key in Settings |
| `CLICKHOUSE_DATABASE` | backend | - | ClickHouse database (auto-configured) |
| `CLICKHOUSE_PASSWORD` | backend | (secret) | ClickHouse password (auto-configured) |
| `ALEMBIC_DATABASE_URL` | backend | - | Postgres for migrations (auto-configured) |
| `S3_SECRET_ACCESS_KEY` | backend | (secret) | Railway Bucket secret key (auto-configured) |
| `SECRETS_ENCRYPTION_KEY` | backend | (secret) | Encrypts stored secrets such as each workspace's OpenRouter key (generated). Changing it makes stored keys unreadable |
| `CLICKHOUSE_ASYNC_INSERT` | backend | 1 | Batch inserts on the ClickHouse side |
| `PORT` | frontend | 3000 | UI port |
| `TRACELY_API` | frontend | - | API on the private network (auto-configured) |
| `TRACELY_REF` | frontend | - | Same as on backend |
| `NODE_OPTIONS` | frontend | --dns-result-order=ipv4first | The API listens on IPv4 only; this keeps server-side requests on IPv4 |
| `NEXT_PUBLIC_TRACELY_PUBLIC_API` | frontend | - | Public API address shown in Settings as the SDK endpoint (auto-configured) |

## Configuration

- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --maxmemory-policy noeviction --appendonly yes --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`

**Category:** AI/ML · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/tracely)
