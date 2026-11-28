# Deploy Formbricks 6.2 Surveys (Postgres, SpiceDB, Hub, Cube, S3) on Railway

Open-source surveys and forms with the full v6 stack and Bucket uploads.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/formbricks-62-surveys-postgres-spicedb-h)

## About

Formbricks is an open-source survey and experience-management platform: link surveys, website and in-app surveys, NPS and feedback analysis. This template runs Formbricks 6.2 with its complete self-hosting stack: the web app, SpiceDB authorization, the Formbricks Hub API and worker, Cube analytics, PostgreSQL 18, Redis and a Railway Bucket for uploads.

Formbricks 6 is more than one container. The Next.js web app keeps its data in PostgreSQL, uses Redis for caching, rate limits and job queues, and asks SpiceDB for every authorization decision. The Hub service stores and processes feedback records (webhooks, enrichments) with a separate worker, and Cube answers the analytics dashboards. All of them share one PostgreSQL server; SpiceDB uses its own database there.

On the first start this template waits for PostgreSQL, applies the migrations of every component, creates the first administrator from your variables before the site answers requests, sets the Bucket's CORS rule for browser uploads and prepares the SpiceDB schema.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Formbricks | [baranberkay96/formbricks-railway](https://github.com/baranberkay96/formbricks-railway) (branch: main) (root: /services/web) | Web service |
| Hub | `ghcr.io/formbricks/hub:0.14.3@sha256:63b85da9a0eb4346dd9350cd2bc82e9fe00b195756ad9a4bd50195ba874d10bc` | Worker |
| Hub Worker | `ghcr.io/formbricks/hub:0.14.3@sha256:63b85da9a0eb4346dd9350cd2bc82e9fe00b195756ad9a4bd50195ba874d10bc` | Worker |
| SpiceDB | [baranberkay96/formbricks-railway](https://github.com/baranberkay96/formbricks-railway) (branch: main) (root: /services/spicedb) | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Cube | [baranberkay96/formbricks-railway](https://github.com/baranberkay96/formbricks-railway) (branch: main) (root: /services/cube) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Formbricks | 3000 | Port the web app listens on. |
| `MAIL_FROM` | Formbricks | - | Optional sender address for invitations and notifications. |
| `REDIS_URL` | Formbricks | - | Redis for cache, rate limits, audit log and job queues. |
| `S3_REGION` | Formbricks | - | Railway Bucket region. |
| `SMTP_HOST` | Formbricks | - | Optional SMTP server (outbound SMTP needs Railway Pro). |
| `SMTP_PORT` | Formbricks | - | SMTP port, e.g. 587. |
| `SMTP_USER` | Formbricks | (secret) | SMTP user name. |
| `ADMIN_NAME` | Formbricks | Admin | Display name of the first admin. |
| `WEBAPP_URL` | Formbricks | - | Public URL of Formbricks. Change it (and the two below) when you add a custom domain. |
| `ADMIN_EMAIL` | Formbricks | - | E-mail of the first admin account, created on the first start. |
| `CRON_SECRET` | Formbricks | (secret) | Secret for internal scheduled API calls. |
| `HUB_API_KEY` | Formbricks | (secret) | API key shared with Hub. |
| `HUB_API_URL` | Formbricks | - | Formbricks Hub API (private network). |
| `DATABASE_URL` | Formbricks | - | PostgreSQL connection string (private network). |
| `NEXTAUTH_URL` | Formbricks | - | Auth base URL (same as WEBAPP_URL). |
| `AUTHZED_TOKEN` | Formbricks | (secret) | SpiceDB preshared key. |
| `S3_ACCESS_KEY` | Formbricks | - | Railway Bucket access key. |
| `S3_SECRET_KEY` | Formbricks | (secret) | Railway Bucket secret key. |
| `SMTP_PASSWORD` | Formbricks | (secret) | SMTP password. |
| `ADMIN_PASSWORD` | Formbricks | (secret) | Password of the first admin (8-128 characters). Change it in the app after the first login. |
| `CUBEJS_API_URL` | Formbricks | - | Cube analytics API (private network). |
| `ENCRYPTION_KEY` | Formbricks | - | Key for encrypted fields (2FA, tokens). Do not change after first use. |
| `S3_BUCKET_NAME` | Formbricks | - | Railway Bucket name. |
| `AUTHZED_ENABLED` | Formbricks | true | SpiceDB authorization (required by Formbricks 6). |
| `BETTER_AUTH_URL` | Formbricks | - | Auth base URL (same as WEBAPP_URL). |
| `NEXTAUTH_SECRET` | Formbricks | (secret) | Legacy name of the session secret (same value). |
| `S3_ENDPOINT_URL` | Formbricks | - | Railway Bucket endpoint. |
| `AUTHZED_ENDPOINT` | Formbricks | - | SpiceDB gRPC address (private network). |
| `AUTHZED_INSECURE` | Formbricks | true | Plain gRPC inside the project's private network. |
| `CUBEJS_API_SECRET` | Formbricks | (secret) | JWT secret shared with Cube. |
| `CUBEJS_JWT_ISSUER` | Formbricks | formbricks-web | JWT issuer for Cube tokens. |
| `BETTER_AUTH_SECRET` | Formbricks | (secret) | Session signing secret. |
| `AUTHZED_CONSISTENCY` | Formbricks | fully_consistent | SpiceDB read consistency (Formbricks 6 default). |
| `CUBEJS_JWT_AUDIENCE` | Formbricks | formbricks-cube | JWT audience for Cube tokens. |
| `S3_FORCE_PATH_STYLE` | Formbricks | 0 | Railway Buckets use virtual-hosted-style URLs. |
| `SMTP_SECURE_ENABLED` | Formbricks | - | 1 for implicit TLS (port 465). |
| `EMAIL_VERIFICATION_DISABLED` | Formbricks | 1 | 1: no verification e-mail on sign-up (no SMTP needed). |
| `PORT` | Hub | 8080 | Hub API port. |
| `API_KEY` | Hub | (secret) | API key Formbricks uses to call Hub. |
| `LOG_LEVEL` | Hub | info | Log level. |
| `LOG_FORMAT` | Hub | json | Log format. |
| `DATABASE_URL` | Hub | - | Shared Formbricks database (Hub tables live next to Formbricks'). |
| `DATABASE_MAX_CONNS` | Hub | 10 | Connection pool size. |
| `FORMBRICKS_HEALTH_URL` | Hub | - | Hub waits for Formbricks (its migrations must run first on the shared database). |
| `API_KEY` | Hub Worker | (secret) | Same key as Hub. |
| `LOG_LEVEL` | Hub Worker | info | Log level. |
| `LOG_FORMAT` | Hub Worker | json | Log format. |
| `DATABASE_URL` | Hub Worker | - | Same database as Hub. |
| `HUB_HEALTH_URL` | Hub Worker | - | Waited for before the worker starts (Hub runs the migrations). |
| `DATABASE_MAX_CONNS` | Hub Worker | 5 | Connection pool size. |
| `PORT` | SpiceDB | 9090 | Metrics/health port (Railway healthcheck). |
| `SPICEDB_ADMIN_DATABASE_URL` | SpiceDB | - | Default database, used once to create the 'spicedb' database. |
| `SPICEDB_DATASTORE_CONN_URI` | SpiceDB | - | SpiceDB datastore: database 'spicedb' on the project Postgres (created on first start). |
| `SPICEDB_GRPC_PRESHARED_KEY` | SpiceDB | - | Preshared key Formbricks uses to call SpiceDB. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Baserow. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Baserow (cache, websockets, Celery broker). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | Cube | 4000 | Cube API port. |
| `CUBEJS_DB_HOST` | Cube | - | Postgres host (private network). |
| `CUBEJS_DB_NAME` | Cube | - | Formbricks database. |
| `CUBEJS_DB_PASS` | Cube | - | Postgres password. |
| `CUBEJS_DB_PORT` | Cube | 5432 | Postgres port. |
| `CUBEJS_DB_TYPE` | Cube | postgres | Cube data source type. |
| `CUBEJS_DB_USER` | Cube | (secret) | Postgres user. |
| `CUBEJS_API_SECRET` | Cube | (secret) | JWT secret shared with Formbricks. |
| `CUBEJS_JWT_ISSUER` | Cube | - | JWT issuer. |
| `CUBEJS_JWT_AUDIENCE` | Cube | - | JWT audience. |
| `CUBEJS_DB_QUERY_TIMEOUT` | Cube | 60s | Query timeout. |
| `CUBEJS_EXTERNAL_DEFAULT` | Cube | false | No Cube Store (single replica, in-memory cache). |
| `CUBEJS_DEFAULT_API_SCOPES` | Cube | meta,data | API scopes exposed to Formbricks. |
| `CUBEJS_CACHE_AND_QUEUE_DRIVER` | Cube | memory | In-memory cache and queue. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'i=0; until wget -q -O /dev/null "$FORMBRICKS_HEALTH_URL"; do i=$((i+1)); if [ $i -ge 360 ]; then echo "Formbricks not healthy after 30 minutes; exiting"; exit 1; fi; echo "waiting for Formbricks migrations ($i)"; sleep 5; done; i=0; until /usr/local/bin/goose -dir /app/migrations postgres "$DATABASE_URL" up && /usr/local/bin/river migrate-up --database-url "$DATABASE_URL"; do i=$((i+1)); if [ $i -ge 60 ]; then echo "Hub migrations still failing"; exit 1; fi; sleep 5; done; exec /app/hub-api'`
- **Start command:** `/bin/sh -c 'until wget -q -O /dev/null "$HUB_HEALTH_URL"; do echo "waiting for Hub"; sleep 5; done; exec /app/hub-worker'`
- **Healthcheck:** `/metrics`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/readyz`

**Category:** Analytics · **Tags:** formbricks, surveys, forms, feedback, nps · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/formbricks-62-surveys-postgres-spicedb-h)
