# Deploy Langfuse v4 on Railway

Self-host Langfuse v4 with ClickHouse, Redis and S3 storage.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langfuse-v4-llm-observability)

## About

Langfuse is the open-source LLM engineering platform: it traces every call your AI app makes, scores and evaluates the output, versions your prompts, and tells you what each model and each user actually costs. This template deploys Langfuse v4 as a complete stack — web, worker, Postgres, ClickHouse, Redis and S3-compatible object storage — already wired together.

Langfuse v4 is not a single container. The web app serves the UI and the ingestion API, a worker drains the ingestion queue and runs evaluations, Postgres holds users, projects and prompts, ClickHouse stores traces and spans, Redis carries the queue, and S3 holds raw event payloads, uploaded media and batch exports. All six have to agree on credentials, and the web service runs two separate migrations on first boot before it answers a request.

This template does that wiring for you. Every connection string is a Railway variable reference, so passwords are generated at deploy time and never typed anywhere. `SALT` and `ENCRYPTION_KEY` are generated once on the web service and referenced by the worker, which keeps API-key hashing and secret decryption consistent across both — getting this wrong is a subtle failure that only shows up later when stored credentials will not decrypt.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2` | Database |
| langfuse-worker | [Amritasha/langfuse-railway](https://github.com/Amritasha/langfuse-railway) (root: worker) | Worker |
| clickhouse | [Amritasha/langfuse-railway](https://github.com/Amritasha/langfuse-railway) (root: clickhouse) | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| langfuse-web | [Amritasha/langfuse-railway](https://github.com/Amritasha/langfuse-railway) (root: web) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | langfuse-worker | 3030 | Port this service listens on. Leave as set. |
| `SALT` | langfuse-worker | - | Salts hashed API keys. Shared with the worker so both agree. |
| `HOSTNAME` | langfuse-worker | 0.0.0.0 | Bind address inside the container. Leave as 0.0.0.0. |
| `DATABASE_URL` | langfuse-worker | - | Postgres connection string. Wired to the Postgres service in this template. |
| `NODE_OPTIONS` | langfuse-worker | --max-old-space-size=3072 | Node.js heap limit. Raise it as ingestion volume grows. |
| `CLICKHOUSE_DB` | langfuse-worker | default | ClickHouse database holding traces and spans. |
| `CLICKHOUSE_URL` | langfuse-worker | - | ClickHouse HTTP endpoint used for queries. |
| `ENCRYPTION_KEY` | langfuse-worker | - | 256-bit hex key that encrypts stored secrets. Shared with the worker. |
| `CLICKHOUSE_USER` | langfuse-worker | (secret) | ClickHouse username. Wired to the clickhouse service. |
| `CLICKHOUSE_PASSWORD` | langfuse-worker | (secret) | ClickHouse password. Generated for you at deploy time. |
| `REDIS_CONNECTION_STRING` | langfuse-worker | - | Redis connection string. Carries the ingestion queue and cache. |
| `CLICKHOUSE_MIGRATION_URL` | langfuse-worker | - | ClickHouse native endpoint used to run schema migrations. |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-worker | false | Must stay false for a single ClickHouse node, or the migration fails. |
| `LANGFUSE_S3_BATCH_EXPORT_BUCKET` | langfuse-worker | - | Bucket name for batch exports, wired to the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_PREFIX` | langfuse-worker | exports/ | Key prefix that keeps this data separate inside the shared bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_REGION` | langfuse-worker | - | S3 region reported by the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-worker | - | Bucket name for raw event payloads, wired to the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-worker | events/ | Key prefix that keeps this data separate inside the shared bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-worker | - | S3 region reported by the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-worker | - | Bucket name for uploaded media, wired to the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-worker | media/ | Key prefix that keeps this data separate inside the shared bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-worker | - | S3 region reported by the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_ENABLED` | langfuse-worker | true | Turns batch exports on. Set to false to disable them. |
| `LANGFUSE_S3_BATCH_EXPORT_ENDPOINT` | langfuse-worker | - | S3 endpoint of the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | langfuse-worker | - | S3 endpoint of the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | langfuse-worker | - | S3 endpoint of the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_ACCESS_KEY_ID` | langfuse-worker | - | S3 access key id for the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | langfuse-worker | - | S3 access key id for the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | langfuse-worker | - | S3 access key id for the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_FORCE_PATH_STYLE` | langfuse-worker | true | Path-style addressing, which the Railway bucket endpoint requires. |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true | Path-style addressing, which the Railway bucket endpoint requires. |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | true | Path-style addressing, which the Railway bucket endpoint requires. |
| `LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | S3 secret key for the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | S3 secret key for the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | S3 secret key for the Railway bucket. |
| `CLICKHOUSE_DB` | clickhouse | default | ClickHouse database holding traces and spans. |
| `CLICKHOUSE_USER` | clickhouse | (secret) | ClickHouse username. Wired to the clickhouse service. |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) | ClickHouse password. Generated for you at deploy time. |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | clickhouse | 1 | Lets the ClickHouse user manage grants on first boot. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | langfuse-web | 3000 | Port the service listens on. Leave as set. |
| `SALT` | langfuse-web | - | Salts hashed API keys. Shared with the worker so both agree. |
| `HOSTNAME` | langfuse-web | 0.0.0.0 | Bind address inside the container. Leave as 0.0.0.0. |
| `DATABASE_URL` | langfuse-web | - | Postgres connection string. Wired to the Postgres service in this template. |
| `NEXTAUTH_URL` | langfuse-web | - | Public URL of the Langfuse web app, used for sign-in callbacks. |
| `NODE_OPTIONS` | langfuse-web | --max-old-space-size=3072 | Node.js heap limit. Raise it as ingestion volume grows. |
| `CLICKHOUSE_DB` | langfuse-web | default | ClickHouse database holding traces and spans. |
| `CLICKHOUSE_URL` | langfuse-web | - | ClickHouse HTTP endpoint used for queries. |
| `ENCRYPTION_KEY` | langfuse-web | - | 256-bit hex key that encrypts stored secrets. Shared with the worker. |
| `CLICKHOUSE_USER` | langfuse-web | (secret) | ClickHouse username. Wired to the clickhouse service. |
| `NEXTAUTH_SECRET` | langfuse-web | (secret) | Signs session cookies. Generated for you at deploy time. |
| `CLICKHOUSE_PASSWORD` | langfuse-web | (secret) | ClickHouse password. Generated for you at deploy time. |
| `REDIS_CONNECTION_STRING` | langfuse-web | - | Redis connection string. Carries the ingestion queue and cache. |
| `CLICKHOUSE_MIGRATION_URL` | langfuse-web | - | ClickHouse native endpoint used to run schema migrations. |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-web | false | Must stay false for a single ClickHouse node, or the migration fails. |
| `LANGFUSE_S3_BATCH_EXPORT_BUCKET` | langfuse-web | - | Bucket name for batch exports, wired to the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_PREFIX` | langfuse-web | exports/ | Key prefix that keeps this data separate inside the shared bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_REGION` | langfuse-web | - | S3 region reported by the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-web | - | Bucket name for raw event payloads, wired to the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-web | events/ | Key prefix that keeps this data separate inside the shared bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-web | - | S3 region reported by the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-web | - | Bucket name for uploaded media, wired to the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-web | media/ | Key prefix that keeps this data separate inside the shared bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-web | - | S3 region reported by the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_ENABLED` | langfuse-web | true | Turns batch exports on. Set to false to disable them. |
| `LANGFUSE_S3_BATCH_EXPORT_ENDPOINT` | langfuse-web | - | S3 endpoint of the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | langfuse-web | - | S3 endpoint of the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | langfuse-web | - | S3 endpoint of the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_ACCESS_KEY_ID` | langfuse-web | - | S3 access key id for the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | langfuse-web | - | S3 access key id for the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | langfuse-web | - | S3 access key id for the Railway bucket. |
| `LANGFUSE_S3_BATCH_EXPORT_FORCE_PATH_STYLE` | langfuse-web | true | Path-style addressing, which the Railway bucket endpoint requires. |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true | Path-style addressing, which the Railway bucket endpoint requires. |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | true | Path-style addressing, which the Railway bucket endpoint requires. |
| `LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY` | langfuse-web | (secret) | S3 secret key for the Railway bucket. |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) | S3 secret key for the Railway bucket. |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) | S3 secret key for the Railway bucket. |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/clickhouse`
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Observability · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/langfuse-v4-llm-observability)
