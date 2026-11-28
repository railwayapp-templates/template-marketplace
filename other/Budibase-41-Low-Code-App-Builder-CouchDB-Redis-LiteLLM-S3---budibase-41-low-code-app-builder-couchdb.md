# Deploy Budibase 4.1 Low-Code App Builder (CouchDB, Redis, LiteLLM, S3) on Railway

Low-code internal tools: apps, worker, CouchDB, AI gateway, file store.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/budibase-41-low-code-app-builder-couchdb)

## About

Budibase is a low-code platform for internal tools: build forms, dashboards, portals and approval apps on top of its built-in database or your own SQL, REST and Google Sheets sources, then add automations and AI agents. This template runs Budibase 4.1 as upstream's multi-service stack: proxy, apps service, worker, CouchDB with search and SQL, Redis, an S3 file store and the LiteLLM AI gateway.

Budibase splits work between an apps service (builder, app runtime, automations), a worker (users, authentication, tenancy, e-mail) and an nginx proxy that routes the public URL to both. Apps and data live in CouchDB, which upstream ships with Lucene search and an SQL layer; Redis holds sessions and queues, and uploaded files and app assets go to an S3-compatible store. Budibase 4 talks to AI providers through a LiteLLM gateway with its own Postgres database.

Each process runs as its own Railway service, as in upstream's compose file, so services can be sized and scaled independently. Budibase forces path-style S3 requests, which Railway Buckets reject, so SeaweedFS replaces upstream's MinIO. The admin account is created from your variables on the first start.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CouchDB | `budibase/database:2.1.0@sha256:d90f656261c9fdccae7f15e73639103bf857b2897f105c4f81711ecd1234dd28` | Database |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Apps | `budibase/apps:v4.1.0@sha256:fb01af5c41d0b1e551fdf133a6201a879ea7df7a370c3cb908e67be562da6209` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Budibase | [baranberkay96/budibase-railway](https://github.com/baranberkay96/budibase-railway) (branch: main) (root: /services/proxy) | Web service |
| Worker | `budibase/worker:v4.1.0@sha256:6f6b82131e20e046201595255b9aafb09acc4c95ba26ddedac0c9714c46d90ff` | Worker |
| Files | [baranberkay96/budibase-railway](https://github.com/baranberkay96/budibase-railway) (branch: main) (root: /services/files) | Database |
| LiteLLM | [baranberkay96/budibase-railway](https://github.com/baranberkay96/budibase-railway) (branch: main) (root: /services/litellm) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | CouchDB | 5984 | CouchDB port (healthcheck). |
| `DATA_DIR` | CouchDB | /data | Data directory (volume). |
| `TARGETBUILD` | CouchDB | docker-compose | Budibase CouchDB layout (data under /data). |
| `COUCHDB_USER` | CouchDB | (secret) | CouchDB admin user. |
| `COUCHDB_PASSWORD` | CouchDB | (secret) | CouchDB admin password. |
| `COUCHDB_ERLANG_COOKIE` | CouchDB | - | Erlang distribution cookie. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by Baserow (cache, websockets, Celery broker). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | Apps | 4002 | Apps service port. |
| `LOG_LEVEL` | Apps | info | Log level. |
| `MINIO_URL` | Apps | - | Object store (S3 API, private network). |
| `REDIS_URL` | Apps | - | Redis host:port (private network). |
| `JWT_SECRET` | Apps | (secret) | Signs sessions. Shared by Apps and Worker. |
| `WORKER_URL` | Apps | - | Worker service (private network). |
| `LITELLM_URL` | Apps | - | LiteLLM AI gateway (private network). |
| `SELF_HOSTED` | Apps | 1 | Self-hosted mode. |
| `COUCH_DB_URL` | Apps | - | CouchDB (private network). |
| `PLATFORM_URL` | Apps | - | Public URL used in links and e-mails. Change it when you add a custom domain. |
| `REDIS_PASSWORD` | Apps | (secret) | Redis password. |
| `COUCH_DB_SQL_URL` | Apps | - | SQS (SQL over CouchDB) in the CouchDB service. |
| `ENABLE_ANALYTICS` | Apps | false | Turn off product analytics. |
| `INTERNAL_API_KEY` | Apps | (secret) | Key Apps and Worker use to call each other. |
| `MINIO_ACCESS_KEY` | Apps | - | Object store access key. |
| `MINIO_SECRET_KEY` | Apps | (secret) | Object store secret key. |
| `API_ENCRYPTION_KEY` | Apps | - | Encrypts stored datasource credentials. Do not change after first use. |
| `LITELLM_MASTER_KEY` | Apps | - | LiteLLM master key. |
| `BB_ADMIN_USER_EMAIL` | Apps | - | E-mail of the admin account, created on the first start. |
| `BUDIBASE_ENVIRONMENT` | Apps | PRODUCTION | Runtime environment. |
| `BB_ADMIN_USER_PASSWORD` | Apps | (secret) | Password of the admin account. Change it in the app after the first login. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL used by Baserow. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Budibase | 10000 | nginx port (public domain and healthcheck). |
| `APPS_UPSTREAM_URL` | Budibase | - | Apps service (private network). |
| `MINIO_UPSTREAM_URL` | Budibase | - | Object store for signed file URLs (private network). |
| `WORKER_UPSTREAM_URL` | Budibase | - | Worker service (private network). |
| `COUCHDB_UPSTREAM_URL` | Budibase | - | CouchDB (private network). |
| `PROXY_RATE_LIMIT_API_PER_SECOND` | Budibase | 50 | API rate limit per client. |
| `PROXY_RATE_LIMIT_WEBHOOKS_PER_SECOND` | Budibase | 10 | Webhook rate limit per client. |
| `PORT` | Worker | 4003 | Worker service port. |
| `APPS_URL` | Worker | - | Apps service (private network). |
| `LOG_LEVEL` | Worker | - | Log level. |
| `MINIO_URL` | Worker | - | Object store (S3 API, private network). |
| `REDIS_URL` | Worker | - | Redis host:port (private network). |
| `JWT_SECRET` | Worker | (secret) | Signs sessions. Shared by Apps and Worker. |
| `LITELLM_URL` | Worker | - | LiteLLM AI gateway (private network). |
| `SELF_HOSTED` | Worker | - | Self-hosted mode. |
| `CLUSTER_PORT` | Worker | 443 | Public HTTPS port behind Railway's edge. |
| `COUCH_DB_URL` | Worker | - | CouchDB (private network). |
| `PLATFORM_URL` | Worker | - | Public URL used in links and e-mails. Change it when you add a custom domain. |
| `REDIS_PASSWORD` | Worker | (secret) | Redis password. |
| `COUCH_DB_SQL_URL` | Worker | - | SQS (SQL over CouchDB) in the CouchDB service. |
| `ENABLE_ANALYTICS` | Worker | - | Turn off product analytics. |
| `INTERNAL_API_KEY` | Worker | (secret) | Key Apps and Worker use to call each other. |
| `MINIO_ACCESS_KEY` | Worker | - | Object store access key. |
| `MINIO_SECRET_KEY` | Worker | (secret) | Object store secret key. |
| `COUCH_DB_PASSWORD` | Worker | (secret) | CouchDB password. |
| `COUCH_DB_USERNAME` | Worker | (secret) | CouchDB user. |
| `API_ENCRYPTION_KEY` | Worker | - | Encrypts stored datasource credentials. Do not change after first use. |
| `LITELLM_MASTER_KEY` | Worker | - | LiteLLM master key. |
| `BUDIBASE_ENVIRONMENT` | Worker | - | Runtime environment. |
| `PORT` | Files | 8333 | S3 API port. |
| `MINIO_ACCESS_KEY` | Files | - | Object store access key used by Apps and Worker. |
| `MINIO_SECRET_KEY` | Files | (secret) | Object store secret key used by Apps and Worker. |
| `HOST` | LiteLLM | 0.0.0.0 | Bind address. A single uvicorn worker on :: is IPv6-only (STANDARD 8.2), so IPv4 here. |
| `PORT` | LiteLLM | 4000 | LiteLLM port. |
| `REDIS_HOST` | LiteLLM | - | Redis host. |
| `REDIS_PORT` | LiteLLM | 6379 | Redis port. |
| `LITELLM_LOG` | LiteLLM | INFO | Log level. |
| `NUM_WORKERS` | LiteLLM | 1 | Uvicorn worker processes (each ~0.8 GB; raise for heavy AI traffic and set HOST=:: when above 1). |
| `DATABASE_URL` | LiteLLM | - | LiteLLM database (models, keys, spend). |
| `LITELLM_MODE` | LiteLLM | PRODUCTION | Production mode. |
| `REDIS_PASSWORD` | LiteLLM | (secret) | Redis password. |
| `LITELLM_SALT_KEY` | LiteLLM | - | Encrypts provider API keys stored in the database. Do not change after first use. |
| `STORE_MODEL_IN_DB` | LiteLLM | True | Models configured from Budibase are stored in Postgres. |
| `LITELLM_CACHE_MODE` | LiteLLM | default_off | Response cache is opt-in per request. |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Master key Budibase uses to manage models. |

## Configuration

- **Healthcheck:** `/_up`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/healthz`
- **Healthcheck:** `/health/readiness`

**Category:** Other · **Tags:** budibase, low-code, internal-tools, app-builder, couchdb · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/budibase-41-low-code-app-builder-couchdb)
