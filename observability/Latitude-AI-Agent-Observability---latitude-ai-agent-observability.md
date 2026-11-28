# Deploy Latitude AI Agent Observability on Railway

Latitude AI agent observability with closed signup and first-login inbox

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/latitude-ai-agent-observability)

## About

Latitude is an open source observability platform for AI agents. It ingests OpenTelemetry traces from your agents, groups them into sessions, finds where they fail, and lets you run evaluations, build datasets and query everything through a REST API or an MCP server.

Latitude's self host stack is five application services (web, API, ingest, workers, workflows) and a migration job, backed by PostgreSQL with pgvector, ClickHouse, two Redis instances, Temporal and an S3 object store.

This template deploys that full stack, pinned to version 0.3.126, with every secret generated at deploy time. It also closes two gaps in the stock setup. Latitude signs users in with emailed magic links and ships no mail server, so the template includes a password protected Mailpit inbox where your first login link arrives. And upstream's API lets anyone create an organization and an API key without logging in, so the API sits behind a small gateway that refuses that route unless you send a secret header.

**Plan requirement:** Hobby plan or higher. ClickHouse, Temporal and the Node services need more memory than the Free and Trial plans allow.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis BullMQ | `redis:7.4.11-alpine` | Database |
| ClickHouse | `clickhouse/clickhouse-server:26.2` | Database |
| Redis | `redis:7.4.11-alpine` | Database |
| Mailpit | `axllent/mailpit:v1.33.1` | Web service |
| Web | `latitudedata/web:0.3.126` | Web service |
| Workflows | `latitudedata/workflows:0.3.126` | Worker |
| Workers | `latitudedata/workers:0.3.126` | Worker |
| Ingest | `latitudedata/ingest:0.3.126` | Web service |
| Postgres | `pgvector/pgvector:0.8.7-pg16` | Database |
| Temporal | `temporalio/auto-setup:1.29.7` | Worker |
| Migrations | `latitudedata/migrations:0.3.126` | Worker |
| SeaweedFS | `chrislusf/seaweedfs:4.47` | Database |
| API | `latitudedata/api:0.3.126` | Worker |
| API Gateway | `caddy:2.11.8-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_PASSWORD` | Redis BullMQ | (secret) | Generated password of the queue Redis. |
| `CLICKHOUSE_DB` | ClickHouse | latitude | Database created on first boot (spans, traces, sessions). |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user created on first boot. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Generated ClickHouse password. |
| `PORT` | Mailpit | 8025 | Mailpit web UI port (Railway healthcheck and domain). |
| `MP_UI_AUTH` | Mailpit | - | Basic auth for the Mailpit UI and API. |
| `MP_MAX_MESSAGES` | Mailpit | 500 | Keep only the newest 500 messages (the inbox lives in the container, not on a volume). |
| `MAILPIT_PASSWORD` | Mailpit | (secret) | Generated password for the Mailpit inbox. Whoever can read this inbox can sign in to Latitude as any user, so keep it secret. |
| `MAILPIT_USERNAME` | Mailpit | (secret) | Username for the Mailpit inbox. |
| `PORT` | Web | 3000 | Port this service listens on. Railway probes the healthcheck on $PORT, so it must equal LAT_WEB_PORT. |
| `NODE_ENV` | Web | production | Run mode. |
| `LAT_API_URL` | Web | - | Public URL of the API (the API Gateway domain). SDKs and MCP clients use it. |
| `LAT_WEB_URL` | Web | - | Public URL of the web UI. Magic links and OAuth redirects are built from it. Change it on every app service if you add a custom domain. |
| `LAT_WEB_PORT` | Web | 3000 | Listen port read by the app. Keep equal to PORT. |
| `LAT_IMAGE_TAG` | Web | 0.3.126 | Version label reported in telemetry. Keep it equal to the image tag. |
| `LAT_INGEST_URL` | Web | - | Public URL of the OTLP ingest endpoint. |
| `LAT_REDIS_HOST` | Web | - | Cache Redis host (locks, rate limiters). The app has no password option for this Redis, so it is private only. |
| `LAT_REDIS_PORT` | Web | 6379 | Cache Redis port. |
| `MIGRATIONS_URL` | Web | - | Template helper: the start command waits for this URL (migrations applied) before starting the app. |
| `LAT_BULLMQ_HOST` | Web | - | Queue Redis host (BullMQ, durable). |
| `LAT_BULLMQ_PORT` | Web | 6379 | Queue Redis port (the app default is 6380, the dev compose mapping). |
| `LAT_DATABASE_URL` | Web | - | Runtime Postgres connection (restricted latitude_app role, subject to row level security). |
| `LAT_CLICKHOUSE_DB` | Web | - | ClickHouse database. |
| `LAT_CLICKHOUSE_URL` | Web | - | ClickHouse HTTP endpoint on the private network. |
| `LAT_OPENAI_API_KEY` | Web | (secret) | Optional. OpenAI key (generation and embeddings). |
| `LAT_STORAGE_DRIVER` | Web | s3 | Object storage driver. Services on Railway do not share a disk, so the fs driver cannot work here. |
| `LAT_VOYAGE_API_KEY` | Web | (secret) | Optional. Voyage AI key (default embeddings and reranking provider). |
| `LAT_BULLMQ_PASSWORD` | Web | (secret) | Queue Redis password. |
| `LAT_CLICKHOUSE_USER` | Web | (secret) | ClickHouse user. |
| `LAT_TRUSTED_ORIGINS` | Web | - | Origins Better Auth accepts. Must contain the web origin or sign in fails. |
| `LAT_TEMPORAL_ADDRESS` | Web | - | Temporal frontend (gRPC) on the private network. |
| `LAT_ANTHROPIC_API_KEY` | Web | (secret) | Optional. Anthropic key (generation). |
| `LAT_STORAGE_S3_BUCKET` | Web | - | Bucket name (created by the SeaweedFS start command). |
| `LAT_STORAGE_S3_REGION` | Web | us-east-1 | Region string for the S3 client (any value works with SeaweedFS). |
| `LAT_ADMIN_DATABASE_URL` | Web | - | Admin Postgres connection (superuser, bypasses row level security). Used by migrations and cross organization queries. |
| `LAT_AI_EMBEDDING_MODEL` | Web | - | Optional. Embedding model. It must emit 2048 dimensional vectors (fixed by the schema). |
| `LAT_BETTER_AUTH_SECRET` | Web | (secret) | Signs sessions and magic link tokens. Generated once; changing it signs everyone out. |
| `LAT_TEMPORAL_NAMESPACE` | Web | default | Temporal namespace (created by auto-setup). |
| `LAT_AI_GENERATION_MODEL` | Web | - | Optional. Model id for the generation provider, for example gpt-5.2. |
| `LAT_CLICKHOUSE_PASSWORD` | Web | (secret) | ClickHouse password (generated on the ClickHouse service). |
| `LAT_STORAGE_S3_ENDPOINT` | Web | - | S3 endpoint (bundled SeaweedFS). For AWS S3 remove this and LAT_STORAGE_S3_FORCE_PATH_STYLE. |
| `LAT_TEMPORAL_TASK_QUEUE` | Web | latitude-workflows | Temporal task queue. |
| `LAT_ALLOWED_EMAIL_DOMAIN` | Web | - | REQUIRED. The one email domain allowed to create accounts, for example acme.com (no @). Latitude has no other signup switch: without it, anyone who can receive a magic link can create an account and an organization on your instance. |
| `LAT_CORS_ALLOWED_ORIGINS` | Web | - | Origins allowed to call the API from a browser. |
| `LAT_AI_EMBEDDING_PROVIDER` | Web | - | Optional. Embeddings provider: voyage (default), openai, google or custom. One time choice: Latitude never re-embeds existing data. |
| `LAT_MASTER_ENCRYPTION_KEY` | Web | - | AES-256-GCM key for stored API keys, provider credentials and integration tokens. Never rotate: stored secrets become unreadable. |
| `LAT_AI_GENERATION_PROVIDER` | Web | - | Optional. Generation provider for AI features (flaggers, evaluations, summaries): openai, anthropic, google, amazon-bedrock or custom. Set together with LAT_AI_GENERATION_MODEL. Unset = Amazon Bedrock, which needs LAT_AWS_* credentials. |
| `LAT_STORAGE_S3_ACCESS_KEY_ID` | Web | - | S3 access key (generated on the SeaweedFS service). |
| `LAT_REDACTION_PSEUDONYM_SECRET` | Web | (secret) | HMAC key for pseudonymized user ids and emails in redacted projects. Rotating it changes every pseudonym. |
| `LAT_STORAGE_S3_FORCE_PATH_STYLE` | Web | true | Path style addressing, required for SeaweedFS. |
| `LAT_STORAGE_S3_SECRET_ACCESS_KEY` | Web | (secret) | S3 secret key (generated on the SeaweedFS service). |
| `PORT` | Workflows | 9091 | Port this service listens on. Railway probes the healthcheck on $PORT, so it must equal LAT_WORKFLOWS_HEALTH_PORT. |
| `NODE_ENV` | Workflows | production | Run mode. |
| `LAT_API_URL` | Workflows | - | Public URL of the API (the API Gateway domain). SDKs and MCP clients use it. |
| `LAT_WEB_URL` | Workflows | - | Public URL of the web UI. Magic links and OAuth redirects are built from it. Change it on every app service if you add a custom domain. |
| `LAT_IMAGE_TAG` | Workflows | 0.3.126 | Version label reported in telemetry. Keep it equal to the image tag. |
| `LAT_INGEST_URL` | Workflows | - | Public URL of the OTLP ingest endpoint. |
| `LAT_REDIS_HOST` | Workflows | - | Cache Redis host (locks, rate limiters). The app has no password option for this Redis, so it is private only. |
| `LAT_REDIS_PORT` | Workflows | 6379 | Cache Redis port. |
| `MIGRATIONS_URL` | Workflows | - | Template helper: the start command waits for this URL (migrations applied) before starting the app. |
| `LAT_BULLMQ_HOST` | Workflows | - | Queue Redis host (BullMQ, durable). |
| `LAT_BULLMQ_PORT` | Workflows | 6379 | Queue Redis port (the app default is 6380, the dev compose mapping). |
| `LAT_DATABASE_URL` | Workflows | - | Runtime Postgres connection (restricted latitude_app role, subject to row level security). |
| `LAT_CLICKHOUSE_DB` | Workflows | - | ClickHouse database. |
| `LAT_CLICKHOUSE_URL` | Workflows | - | ClickHouse HTTP endpoint on the private network. |
| `LAT_OPENAI_API_KEY` | Workflows | (secret) | Optional. Follows the Web service (LAT_OPENAI_API_KEY); empty when unset there. |
| `LAT_STORAGE_DRIVER` | Workflows | s3 | Object storage driver. Services on Railway do not share a disk, so the fs driver cannot work here. |
| `LAT_VOYAGE_API_KEY` | Workflows | (secret) | Optional. Follows the Web service (LAT_VOYAGE_API_KEY); empty when unset there. |
| `LAT_BULLMQ_PASSWORD` | Workflows | (secret) | Queue Redis password. |
| `LAT_CLICKHOUSE_USER` | Workflows | (secret) | ClickHouse user. |
| `LAT_TRUSTED_ORIGINS` | Workflows | - | Origins Better Auth accepts. Must contain the web origin or sign in fails. |
| `LAT_TEMPORAL_ADDRESS` | Workflows | - | Temporal frontend (gRPC) on the private network. |
| `LAT_ANTHROPIC_API_KEY` | Workflows | (secret) | Optional. Follows the Web service (LAT_ANTHROPIC_API_KEY); empty when unset there. |
| `LAT_STORAGE_S3_BUCKET` | Workflows | - | Bucket name (created by the SeaweedFS start command). |
| `LAT_STORAGE_S3_REGION` | Workflows | us-east-1 | Region string for the S3 client (any value works with SeaweedFS). |
| `LAT_ADMIN_DATABASE_URL` | Workflows | - | Admin Postgres connection (superuser, bypasses row level security). Used by migrations and cross organization queries. |
| `LAT_AI_EMBEDDING_MODEL` | Workflows | - | Optional. Follows the Web service (LAT_AI_EMBEDDING_MODEL); empty when unset there. |
| `LAT_BETTER_AUTH_SECRET` | Workflows | (secret) | Same value as the Web service (LAT_BETTER_AUTH_SECRET). |
| `LAT_TEMPORAL_NAMESPACE` | Workflows | default | Temporal namespace (created by auto-setup). |
| `LAT_AI_GENERATION_MODEL` | Workflows | - | Optional. Follows the Web service (LAT_AI_GENERATION_MODEL); empty when unset there. |
| `LAT_CLICKHOUSE_PASSWORD` | Workflows | (secret) | ClickHouse password (generated on the ClickHouse service). |
| `LAT_STORAGE_S3_ENDPOINT` | Workflows | - | S3 endpoint (bundled SeaweedFS). For AWS S3 remove this and LAT_STORAGE_S3_FORCE_PATH_STYLE. |
| `LAT_TEMPORAL_TASK_QUEUE` | Workflows | latitude-workflows | Temporal task queue. |
| `LAT_CORS_ALLOWED_ORIGINS` | Workflows | - | Origins allowed to call the API from a browser. |
| `LAT_AI_EMBEDDING_PROVIDER` | Workflows | - | Optional. Follows the Web service (LAT_AI_EMBEDDING_PROVIDER); empty when unset there. |
| `LAT_MASTER_ENCRYPTION_KEY` | Workflows | - | Same value as the Web service (LAT_MASTER_ENCRYPTION_KEY). |
| `LAT_WORKFLOWS_HEALTH_PORT` | Workflows | 9091 | Listen port read by the app. Keep equal to PORT. |
| `LAT_AI_GENERATION_PROVIDER` | Workflows | - | Optional. Follows the Web service (LAT_AI_GENERATION_PROVIDER); empty when unset there. |
| `LAT_STORAGE_S3_ACCESS_KEY_ID` | Workflows | - | S3 access key (generated on the SeaweedFS service). |
| `LAT_REDACTION_PSEUDONYM_SECRET` | Workflows | (secret) | Same value as the Web service (LAT_REDACTION_PSEUDONYM_SECRET). |
| `LAT_STORAGE_S3_FORCE_PATH_STYLE` | Workflows | true | Path style addressing, required for SeaweedFS. |
| `LAT_STORAGE_S3_SECRET_ACCESS_KEY` | Workflows | (secret) | S3 secret key (generated on the SeaweedFS service). |
| `PORT` | Workers | 9090 | Port this service listens on. Railway probes the healthcheck on $PORT, so it must equal LAT_WORKERS_HEALTH_PORT. |
| `NODE_ENV` | Workers | production | Run mode. |
| `LAT_API_URL` | Workers | - | Public URL of the API (the API Gateway domain). SDKs and MCP clients use it. |
| `LAT_WEB_URL` | Workers | - | Public URL of the web UI. Magic links and OAuth redirects are built from it. Change it on every app service if you add a custom domain. |
| `LAT_IMAGE_TAG` | Workers | 0.3.126 | Version label reported in telemetry. Keep it equal to the image tag. |
| `LAT_SMTP_FROM` | Workers | - | Optional. From address for SMTP mail, for example noreply@acme.com. |
| `LAT_SMTP_HOST` | Workers | - | Optional. Real SMTP server (SES, Postmark, SendGrid SMTP...). When host, user and pass are all set, mail goes here instead of Mailpit. Set LAT_ALLOWED_EMAIL_DOMAIN on Web first. |
| `LAT_SMTP_PASS` | Workers | - | Optional. SMTP password. |
| `LAT_SMTP_PORT` | Workers | - | Optional. SMTP port (default 587; 465 uses TLS). |
| `LAT_SMTP_USER` | Workers | (secret) | Optional. SMTP username. |
| `LAT_INGEST_URL` | Workers | - | Public URL of the OTLP ingest endpoint. |
| `LAT_REDIS_HOST` | Workers | - | Cache Redis host (locks, rate limiters). The app has no password option for this Redis, so it is private only. |
| `LAT_REDIS_PORT` | Workers | 6379 | Cache Redis port. |
| `MIGRATIONS_URL` | Workers | - | Template helper: the start command waits for this URL (migrations applied) before starting the app. |
| `LAT_BULLMQ_HOST` | Workers | - | Queue Redis host (BullMQ, durable). |
| `LAT_BULLMQ_PORT` | Workers | 6379 | Queue Redis port (the app default is 6380, the dev compose mapping). |
| `LAT_DATABASE_URL` | Workers | - | Runtime Postgres connection (restricted latitude_app role, subject to row level security). |
| `LAT_MAILPIT_FROM` | Workers | noreply@latitude.local | From address for mail captured by Mailpit. |
| `LAT_MAILPIT_HOST` | Workers | - | Bundled Mailpit inbox (SMTP capture). Used only while no SMTP or Mailgun transport is set. |
| `LAT_MAILPIT_PORT` | Workers | 1025 | Mailpit SMTP port. |
| `LAT_CLICKHOUSE_DB` | Workers | - | ClickHouse database. |
| `LAT_CLICKHOUSE_URL` | Workers | - | ClickHouse HTTP endpoint on the private network. |
| `LAT_OPENAI_API_KEY` | Workers | (secret) | Optional. Follows the Web service (LAT_OPENAI_API_KEY); empty when unset there. |
| `LAT_STORAGE_DRIVER` | Workers | s3 | Object storage driver. Services on Railway do not share a disk, so the fs driver cannot work here. |
| `LAT_VOYAGE_API_KEY` | Workers | (secret) | Optional. Follows the Web service (LAT_VOYAGE_API_KEY); empty when unset there. |
| `LAT_BULLMQ_PASSWORD` | Workers | (secret) | Queue Redis password. |
| `LAT_CLICKHOUSE_USER` | Workers | (secret) | ClickHouse user. |
| `LAT_TRUSTED_ORIGINS` | Workers | - | Origins Better Auth accepts. Must contain the web origin or sign in fails. |
| `LAT_TEMPORAL_ADDRESS` | Workers | - | Temporal frontend (gRPC) on the private network. |
| `LAT_ANTHROPIC_API_KEY` | Workers | (secret) | Optional. Follows the Web service (LAT_ANTHROPIC_API_KEY); empty when unset there. |
| `LAT_STORAGE_S3_BUCKET` | Workers | - | Bucket name (created by the SeaweedFS start command). |
| `LAT_STORAGE_S3_REGION` | Workers | us-east-1 | Region string for the S3 client (any value works with SeaweedFS). |
| `LAT_ADMIN_DATABASE_URL` | Workers | - | Admin Postgres connection (superuser, bypasses row level security). Used by migrations and cross organization queries. |
| `LAT_AI_EMBEDDING_MODEL` | Workers | - | Optional. Follows the Web service (LAT_AI_EMBEDDING_MODEL); empty when unset there. |
| `LAT_BETTER_AUTH_SECRET` | Workers | (secret) | Same value as the Web service (LAT_BETTER_AUTH_SECRET). |
| `LAT_TEMPORAL_NAMESPACE` | Workers | default | Temporal namespace (created by auto-setup). |
| `LAT_AI_GENERATION_MODEL` | Workers | - | Optional. Follows the Web service (LAT_AI_GENERATION_MODEL); empty when unset there. |
| `LAT_CLICKHOUSE_PASSWORD` | Workers | (secret) | ClickHouse password (generated on the ClickHouse service). |
| `LAT_STORAGE_S3_ENDPOINT` | Workers | - | S3 endpoint (bundled SeaweedFS). For AWS S3 remove this and LAT_STORAGE_S3_FORCE_PATH_STYLE. |
| `LAT_TEMPORAL_TASK_QUEUE` | Workers | latitude-workflows | Temporal task queue. |
| `LAT_WORKERS_HEALTH_PORT` | Workers | 9090 | Listen port read by the app. Keep equal to PORT. |
| `LAT_CORS_ALLOWED_ORIGINS` | Workers | - | Origins allowed to call the API from a browser. |
| `LAT_AI_EMBEDDING_PROVIDER` | Workers | - | Optional. Follows the Web service (LAT_AI_EMBEDDING_PROVIDER); empty when unset there. |
| `LAT_MASTER_ENCRYPTION_KEY` | Workers | - | Same value as the Web service (LAT_MASTER_ENCRYPTION_KEY). |
| `LAT_AI_GENERATION_PROVIDER` | Workers | - | Optional. Follows the Web service (LAT_AI_GENERATION_PROVIDER); empty when unset there. |
| `LAT_STORAGE_S3_ACCESS_KEY_ID` | Workers | - | S3 access key (generated on the SeaweedFS service). |
| `LAT_REDACTION_PSEUDONYM_SECRET` | Workers | (secret) | Same value as the Web service (LAT_REDACTION_PSEUDONYM_SECRET). |
| `LAT_STORAGE_S3_FORCE_PATH_STYLE` | Workers | true | Path style addressing, required for SeaweedFS. |
| `LAT_STORAGE_S3_SECRET_ACCESS_KEY` | Workers | (secret) | S3 secret key (generated on the SeaweedFS service). |
| `PORT` | Ingest | 3002 | Port this service listens on. Railway probes the healthcheck on $PORT, so it must equal LAT_INGEST_PORT. |
| `NODE_ENV` | Ingest | production | Run mode. |
| `LAT_API_URL` | Ingest | - | Public URL of the API (the API Gateway domain). SDKs and MCP clients use it. |
| `LAT_WEB_URL` | Ingest | - | Public URL of the web UI. Magic links and OAuth redirects are built from it. Change it on every app service if you add a custom domain. |
| `LAT_IMAGE_TAG` | Ingest | 0.3.126 | Version label reported in telemetry. Keep it equal to the image tag. |
| `LAT_INGEST_URL` | Ingest | - | Public URL of the OTLP ingest endpoint. |
| `LAT_REDIS_HOST` | Ingest | - | Cache Redis host (locks, rate limiters). The app has no password option for this Redis, so it is private only. |
| `LAT_REDIS_PORT` | Ingest | 6379 | Cache Redis port. |
| `MIGRATIONS_URL` | Ingest | - | Template helper: the start command waits for this URL (migrations applied) before starting the app. |
| `LAT_BULLMQ_HOST` | Ingest | - | Queue Redis host (BullMQ, durable). |
| `LAT_BULLMQ_PORT` | Ingest | 6379 | Queue Redis port (the app default is 6380, the dev compose mapping). |
| `LAT_INGEST_PORT` | Ingest | 3002 | Listen port read by the app. Keep equal to PORT. |
| `LAT_DATABASE_URL` | Ingest | - | Runtime Postgres connection (restricted latitude_app role, subject to row level security). |
| `LAT_CLICKHOUSE_DB` | Ingest | - | ClickHouse database. |
| `LAT_CLICKHOUSE_URL` | Ingest | - | ClickHouse HTTP endpoint on the private network. |
| `LAT_STORAGE_DRIVER` | Ingest | s3 | Object storage driver. Services on Railway do not share a disk, so the fs driver cannot work here. |
| `LAT_BULLMQ_PASSWORD` | Ingest | (secret) | Queue Redis password. |
| `LAT_CLICKHOUSE_USER` | Ingest | (secret) | ClickHouse user. |
| `LAT_TRUSTED_ORIGINS` | Ingest | - | Origins Better Auth accepts. Must contain the web origin or sign in fails. |
| `LAT_TEMPORAL_ADDRESS` | Ingest | - | Temporal frontend (gRPC) on the private network. |
| `LAT_STORAGE_S3_BUCKET` | Ingest | - | Bucket name (created by the SeaweedFS start command). |
| `LAT_STORAGE_S3_REGION` | Ingest | us-east-1 | Region string for the S3 client (any value works with SeaweedFS). |
| `LAT_ADMIN_DATABASE_URL` | Ingest | - | Admin Postgres connection (superuser, bypasses row level security). Used by migrations and cross organization queries. |
| `LAT_BETTER_AUTH_SECRET` | Ingest | (secret) | Same value as the Web service (LAT_BETTER_AUTH_SECRET). |
| `LAT_TEMPORAL_NAMESPACE` | Ingest | default | Temporal namespace (created by auto-setup). |
| `LAT_CLICKHOUSE_PASSWORD` | Ingest | (secret) | ClickHouse password (generated on the ClickHouse service). |
| `LAT_STORAGE_S3_ENDPOINT` | Ingest | - | S3 endpoint (bundled SeaweedFS). For AWS S3 remove this and LAT_STORAGE_S3_FORCE_PATH_STYLE. |
| `LAT_TEMPORAL_TASK_QUEUE` | Ingest | latitude-workflows | Temporal task queue. |
| `LAT_CORS_ALLOWED_ORIGINS` | Ingest | - | Origins allowed to call the API from a browser. |
| `LAT_MASTER_ENCRYPTION_KEY` | Ingest | - | Same value as the Web service (LAT_MASTER_ENCRYPTION_KEY). |
| `LAT_STORAGE_S3_ACCESS_KEY_ID` | Ingest | - | S3 access key (generated on the SeaweedFS service). |
| `LAT_REDACTION_PSEUDONYM_SECRET` | Ingest | (secret) | Same value as the Web service (LAT_REDACTION_PSEUDONYM_SECRET). |
| `LAT_STORAGE_S3_FORCE_PATH_STYLE` | Ingest | true | Path style addressing, required for SeaweedFS. |
| `LAT_STORAGE_S3_SECRET_ACCESS_KEY` | Ingest | (secret) | S3 secret key (generated on the SeaweedFS service). |
| `POSTGRES_DB` | Postgres | latitude | Application database. Temporal creates its own temporal and temporal_visibility databases on this server. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser (migrations, admin queries, Temporal). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated superuser password. |
| `POSTGRES_RUNTIME_USER` | Postgres | (secret) | Restricted runtime role the apps connect as (row level security). Fixed: upstream migrations grant to latitude_app by name. |
| `POSTGRES_RUNTIME_PASSWORD` | Postgres | (secret) | Generated password of the runtime role. Written once, when the data directory is initialized. |
| `DB` | Temporal | postgres12 | Temporal persistence plugin (Postgres 12 and newer). |
| `DBNAME` | Temporal | temporal | Temporal default store database. |
| `DB_PORT` | Temporal | 5432 | Postgres port. |
| `BIND_ON_IP` | Temporal | 0.0.0.0 | Listen on all interfaces (the image default is loopback only). |
| `POSTGRES_PWD` | Temporal | - | Postgres superuser password. |
| `POSTGRES_USER` | Temporal | (secret) | Postgres superuser: auto-setup creates the temporal databases. |
| `POSTGRES_SEEDS` | Temporal | - | Postgres host. |
| `TEMPORAL_ADDRESS` | Temporal | 127.0.0.1:7233 | Address the image's own setup scripts use to reach the server. |
| `DEFAULT_NAMESPACE` | Temporal | default | Namespace Latitude uses (LAT_TEMPORAL_NAMESPACE). |
| `VISIBILITY_DBNAME` | Temporal | temporal_visibility | Temporal visibility database (Postgres, no Elasticsearch). |
| `TEMPORAL_BROADCAST_ADDRESS` | Temporal | 127.0.0.1 | Single node membership address. Without it Temporal advertises the container hostname. |
| `SKIP_DEFAULT_NAMESPACE_CREATION` | Temporal | false | Create the default namespace on first boot. |
| `PORT` | Migrations | 8080 | Port of the migration gate: answers 200 only after migrations are applied. The app services wait for it. |
| `TEMPORAL_HOST` | Migrations | - | Template helper: the gate also waits for Temporal on port 7233. |
| `LAT_CLICKHOUSE_DB` | Migrations | - | ClickHouse database. |
| `LAT_CLICKHOUSE_URL` | Migrations | - | ClickHouse HTTP endpoint on the private network. |
| `LAT_CLICKHOUSE_USER` | Migrations | (secret) | ClickHouse user. |
| `LAT_ADMIN_DATABASE_URL` | Migrations | - | Admin Postgres connection (superuser, bypasses row level security). Used by migrations and cross organization queries. |
| `LAT_CLICKHOUSE_PASSWORD` | Migrations | (secret) | ClickHouse password (generated on the ClickHouse service). |
| `LAT_CLICKHOUSE_MIGRATION_URL` | Migrations | - | ClickHouse native protocol endpoint used by goose (host and port only). |
| `LAT_CLICKHOUSE_CLUSTER_ENABLED` | Migrations | false | Single node ClickHouse: use the unclustered migrations. |
| `S3_BUCKET` | SeaweedFS | latitude | Bucket created on boot. |
| `S3_ACCESS_KEY` | SeaweedFS | - | Generated S3 access key. |
| `S3_SECRET_KEY` | SeaweedFS | (secret) | Generated S3 secret key. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | SeaweedFS | true | Alpine image: enables Railway private DNS resolution. |
| `PORT` | API | 3001 | Port this service listens on. Railway probes the healthcheck on $PORT, so it must equal LAT_API_PORT. |
| `NODE_ENV` | API | production | Run mode. |
| `LAT_API_URL` | API | - | Public URL of the API (the API Gateway domain). SDKs and MCP clients use it. |
| `LAT_WEB_URL` | API | - | Public URL of the web UI. Magic links and OAuth redirects are built from it. Change it on every app service if you add a custom domain. |
| `LAT_API_PORT` | API | 3001 | Listen port read by the app. Keep equal to PORT. |
| `LAT_IMAGE_TAG` | API | 0.3.126 | Version label reported in telemetry. Keep it equal to the image tag. |
| `LAT_INGEST_URL` | API | - | Public URL of the OTLP ingest endpoint. |
| `LAT_REDIS_HOST` | API | - | Cache Redis host (locks, rate limiters). The app has no password option for this Redis, so it is private only. |
| `LAT_REDIS_PORT` | API | 6379 | Cache Redis port. |
| `MIGRATIONS_URL` | API | - | Template helper: the start command waits for this URL (migrations applied) before starting the app. |
| `LAT_BULLMQ_HOST` | API | - | Queue Redis host (BullMQ, durable). |
| `LAT_BULLMQ_PORT` | API | 6379 | Queue Redis port (the app default is 6380, the dev compose mapping). |
| `LAT_DATABASE_URL` | API | - | Runtime Postgres connection (restricted latitude_app role, subject to row level security). |
| `LAT_CLICKHOUSE_DB` | API | - | ClickHouse database. |
| `LAT_CLICKHOUSE_URL` | API | - | ClickHouse HTTP endpoint on the private network. |
| `LAT_STORAGE_DRIVER` | API | s3 | Object storage driver. Services on Railway do not share a disk, so the fs driver cannot work here. |
| `LAT_BULLMQ_PASSWORD` | API | (secret) | Queue Redis password. |
| `LAT_CLICKHOUSE_USER` | API | (secret) | ClickHouse user. |
| `LAT_TRUSTED_ORIGINS` | API | - | Origins Better Auth accepts. Must contain the web origin or sign in fails. |
| `LAT_TEMPORAL_ADDRESS` | API | - | Temporal frontend (gRPC) on the private network. |
| `LAT_STORAGE_S3_BUCKET` | API | - | Bucket name (created by the SeaweedFS start command). |
| `LAT_STORAGE_S3_REGION` | API | us-east-1 | Region string for the S3 client (any value works with SeaweedFS). |
| `LAT_ADMIN_DATABASE_URL` | API | - | Admin Postgres connection (superuser, bypasses row level security). Used by migrations and cross organization queries. |
| `LAT_BETTER_AUTH_SECRET` | API | (secret) | Same value as the Web service (LAT_BETTER_AUTH_SECRET). |
| `LAT_TEMPORAL_NAMESPACE` | API | default | Temporal namespace (created by auto-setup). |
| `LAT_CLICKHOUSE_PASSWORD` | API | (secret) | ClickHouse password (generated on the ClickHouse service). |
| `LAT_STORAGE_S3_ENDPOINT` | API | - | S3 endpoint (bundled SeaweedFS). For AWS S3 remove this and LAT_STORAGE_S3_FORCE_PATH_STYLE. |
| `LAT_TEMPORAL_TASK_QUEUE` | API | latitude-workflows | Temporal task queue. |
| `LAT_CORS_ALLOWED_ORIGINS` | API | - | Origins allowed to call the API from a browser. |
| `LAT_MASTER_ENCRYPTION_KEY` | API | - | Same value as the Web service (LAT_MASTER_ENCRYPTION_KEY). |
| `LAT_STORAGE_S3_ACCESS_KEY_ID` | API | - | S3 access key (generated on the SeaweedFS service). |
| `LAT_REDACTION_PSEUDONYM_SECRET` | API | (secret) | Same value as the Web service (LAT_REDACTION_PSEUDONYM_SECRET). |
| `LAT_STORAGE_S3_FORCE_PATH_STYLE` | API | true | Path style addressing, required for SeaweedFS. |
| `LAT_STORAGE_S3_SECRET_ACCESS_KEY` | API | (secret) | S3 secret key (generated on the SeaweedFS service). |
| `PORT` | API Gateway | 8080 | Port the gateway listens on and Railway probes at /gateway-health. |
| `UPSTREAM` | API Gateway | - | Private address of the API service. The API has no public domain; all traffic enters through this gateway. |
| `BOOTSTRAP_TOKEN` | API Gateway | (secret) | Upstream's POST /v1/account/bootstrap needs no authentication and would hand anyone an organization and an API key. The gateway refuses it unless the request carries this value in the X-Bootstrap-Token header. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | API Gateway | true | Alpine image: enables Railway private DNS resolution. |

## Configuration

- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data --bind :: 0.0.0.0'`
- **Volume:** `/data`
- **Start command:** `bash -c 'mkdir -p /etc/clickhouse-server/config.d && echo PGNsaWNraG91c2U+CiAgICA8bGlzdGVuX2hvc3Q+Ojo8L2xpc3Rlbl9ob3N0PgogICAgPGxpc3Rlbl90cnk+MTwvbGlzdGVuX3RyeT4KICAgIDxsb2dnZXI+CiAgICAgICAgPGxldmVsPndhcm5pbmc8L2xldmVsPgogICAgICAgIDxjb25zb2xlPnRydWU8L2NvbnNvbGU+CiAgICA8L2xvZ2dlcj4KICAgIDxxdWVyeV9sb2c+CiAgICAgICAgPHR0bD5ldmVudF9kYXRlICsgSU5URVJWQUwgMyBEQVkgREVMRVRFPC90dGw+CiAgICAgICAgPGZsdXNoX2ludGVydmFsX21pbGxpc2Vjb25kcz42MDAwMDwvZmx1c2hfaW50ZXJ2YWxfbWlsbGlzZWNvbmRzPgogICAgPC9xdWVyeV9sb2c+CiAgICA8dHJhY2VfbG9nIHJlbW92ZT0iMSIvPgogICAgPHRleHRfbG9nIHJlbW92ZT0iMSIvPgogICAgPG1ldHJpY19sb2cgcmVtb3ZlPSIxIi8+CiAgICA8YXN5bmNocm9ub3VzX21ldHJpY19sb2cgcmVtb3ZlPSIxIi8+CiAgICA8bGF0ZW5jeV9sb2cgcmVtb3ZlPSIxIi8+CiAgICA8cXVlcnlfbWV0cmljX2xvZyByZW1vdmU9IjEiLz4KICAgIDxwcm9jZXNzb3JzX3Byb2ZpbGVfbG9nIHJlbW92ZT0iMSIvPgogICAgPHBhcnRfbG9nIHJlbW92ZT0iMSIvPgogICAgPGVycm9yX2xvZyByZW1vdmU9IjEiLz4KPC9jbGlja2hvdXNlPgo= | base64 -d > /etc/clickhouse-server/config.d/railway.xml && exec /entrypoint.sh'`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --protected-mode no --save "" --appendonly no --bind :: 0.0.0.0'`
- **Healthcheck:** `/livez`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCB3cmFwcGVyIGZvciB3ZWIgLyBhcGkgLyBpbmdlc3QgLyB3b3JrZXJzIC8gd29ya2Zsb3dzIChiYXNlNjQtZW1iZWRkZWQpLgojIFN0YW5kcyBpbiBmb3IgY29tcG9zZSdzIGRlcGVuZHNfb246IG1pZ3JhdGlvbnMgKHNlcnZpY2VfY29tcGxldGVkX3N1Y2Nlc3NmdWxseSk6IGJsb2NrIHVudGlsIHRoZQojIE1pZ3JhdGlvbnMgc2VydmljZSBhbnN3ZXJzIChzY2hlbWEgYXBwbGllZCwgVGVtcG9yYWwgcmVhY2hhYmxlKSwgdGhlbiBleGVjIHRoZSBpbWFnZSdzIG93biBDTUQuCnNldCAtZQo6ICIke01JR1JBVElPTlNfVVJMOj9NSUdSQVRJT05TX1VSTCBpcyByZXF1aXJlZH0iCnVudGlsIGN1cmwgLWZzUyAtbyAvZGV2L251bGwgLS1tYXgtdGltZSA1ICIkTUlHUkFUSU9OU19VUkwiOyBkbwogIGVjaG8gIndhaXRpbmcgZm9yIHRoZSBNaWdyYXRpb25zIHNlcnZpY2UgYXQgJE1JR1JBVElPTlNfVVJMIgogIHNsZWVwIDUKZG9uZQpleGVjICIkQCIK | base64 -d > /tmp/wait-migrations.sh && exec sh /tmp/wait-migrations.sh node --enable-source-maps --no-experimental-webstorage apps/web/.output/server/index.mjs'`
- **Healthcheck:** `/api/health`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCB3cmFwcGVyIGZvciB3ZWIgLyBhcGkgLyBpbmdlc3QgLyB3b3JrZXJzIC8gd29ya2Zsb3dzIChiYXNlNjQtZW1iZWRkZWQpLgojIFN0YW5kcyBpbiBmb3IgY29tcG9zZSdzIGRlcGVuZHNfb246IG1pZ3JhdGlvbnMgKHNlcnZpY2VfY29tcGxldGVkX3N1Y2Nlc3NmdWxseSk6IGJsb2NrIHVudGlsIHRoZQojIE1pZ3JhdGlvbnMgc2VydmljZSBhbnN3ZXJzIChzY2hlbWEgYXBwbGllZCwgVGVtcG9yYWwgcmVhY2hhYmxlKSwgdGhlbiBleGVjIHRoZSBpbWFnZSdzIG93biBDTUQuCnNldCAtZQo6ICIke01JR1JBVElPTlNfVVJMOj9NSUdSQVRJT05TX1VSTCBpcyByZXF1aXJlZH0iCnVudGlsIGN1cmwgLWZzUyAtbyAvZGV2L251bGwgLS1tYXgtdGltZSA1ICIkTUlHUkFUSU9OU19VUkwiOyBkbwogIGVjaG8gIndhaXRpbmcgZm9yIHRoZSBNaWdyYXRpb25zIHNlcnZpY2UgYXQgJE1JR1JBVElPTlNfVVJMIgogIHNsZWVwIDUKZG9uZQpleGVjICIkQCIK | base64 -d > /tmp/wait-migrations.sh && exec sh /tmp/wait-migrations.sh node --enable-source-maps apps/workflows/dist/server.cjs'`
- **Healthcheck:** `/health`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCB3cmFwcGVyIGZvciB3ZWIgLyBhcGkgLyBpbmdlc3QgLyB3b3JrZXJzIC8gd29ya2Zsb3dzIChiYXNlNjQtZW1iZWRkZWQpLgojIFN0YW5kcyBpbiBmb3IgY29tcG9zZSdzIGRlcGVuZHNfb246IG1pZ3JhdGlvbnMgKHNlcnZpY2VfY29tcGxldGVkX3N1Y2Nlc3NmdWxseSk6IGJsb2NrIHVudGlsIHRoZQojIE1pZ3JhdGlvbnMgc2VydmljZSBhbnN3ZXJzIChzY2hlbWEgYXBwbGllZCwgVGVtcG9yYWwgcmVhY2hhYmxlKSwgdGhlbiBleGVjIHRoZSBpbWFnZSdzIG93biBDTUQuCnNldCAtZQo6ICIke01JR1JBVElPTlNfVVJMOj9NSUdSQVRJT05TX1VSTCBpcyByZXF1aXJlZH0iCnVudGlsIGN1cmwgLWZzUyAtbyAvZGV2L251bGwgLS1tYXgtdGltZSA1ICIkTUlHUkFUSU9OU19VUkwiOyBkbwogIGVjaG8gIndhaXRpbmcgZm9yIHRoZSBNaWdyYXRpb25zIHNlcnZpY2UgYXQgJE1JR1JBVElPTlNfVVJMIgogIHNsZWVwIDUKZG9uZQpleGVjICIkQCIK | base64 -d > /tmp/wait-migrations.sh && exec sh /tmp/wait-migrations.sh node --enable-source-maps apps/workers/dist/server.cjs'`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCB3cmFwcGVyIGZvciB3ZWIgLyBhcGkgLyBpbmdlc3QgLyB3b3JrZXJzIC8gd29ya2Zsb3dzIChiYXNlNjQtZW1iZWRkZWQpLgojIFN0YW5kcyBpbiBmb3IgY29tcG9zZSdzIGRlcGVuZHNfb246IG1pZ3JhdGlvbnMgKHNlcnZpY2VfY29tcGxldGVkX3N1Y2Nlc3NmdWxseSk6IGJsb2NrIHVudGlsIHRoZQojIE1pZ3JhdGlvbnMgc2VydmljZSBhbnN3ZXJzIChzY2hlbWEgYXBwbGllZCwgVGVtcG9yYWwgcmVhY2hhYmxlKSwgdGhlbiBleGVjIHRoZSBpbWFnZSdzIG93biBDTUQuCnNldCAtZQo6ICIke01JR1JBVElPTlNfVVJMOj9NSUdSQVRJT05TX1VSTCBpcyByZXF1aXJlZH0iCnVudGlsIGN1cmwgLWZzUyAtbyAvZGV2L251bGwgLS1tYXgtdGltZSA1ICIkTUlHUkFUSU9OU19VUkwiOyBkbwogIGVjaG8gIndhaXRpbmcgZm9yIHRoZSBNaWdyYXRpb25zIHNlcnZpY2UgYXQgJE1JR1JBVElPTlNfVVJMIgogIHNsZWVwIDUKZG9uZQpleGVjICIkQCIK | base64 -d > /tmp/wait-migrations.sh && exec sh /tmp/wait-migrations.sh node --enable-source-maps apps/ingest/dist/server.cjs'`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCBjb21tYW5kIGZvciBQb3N0Z3JlcyAoYmFzZTY0LWVtYmVkZGVkKS4gUmVwbGFjZXMgdXBzdHJlYW0ncyBiaW5kLW1vdW50ZWQKIyBkb2NrZXIvaW5pdC1kYi5zaDogd3JpdGVzIHRoZSBpbml0IFNRTCB0aGF0IGNyZWF0ZXMgdGhlIHJlc3RyaWN0ZWQgUkxTIHJ1bnRpbWUgcm9sZSwgdGhlbgojIGhhbmRzIG9mZiB0byB0aGUgc3RvY2sgZW50cnlwb2ludCAod2hpY2ggZHJvcHMgcHJpdmlsZWdlcyBhbmQgb25seSBydW5zIGluaXQgc2NyaXB0cyBvbiBhbgojIGVtcHR5IGRhdGEgZGlyZWN0b3J5KS4gVGhlIHJvbGUgbXVzdCBleGlzdCBCRUZPUkUgbWlncmF0aW9ucyBydW46IG1pZ3JhdGlvbgojIDIwMjYwMzEwMDkwOTA5X3NldHVwLXJ1bnRpbWUtZGItdXNlciBvbmx5IGdyYW50cyB0byBsYXRpdHVkZV9hcHAgd2hlbiB0aGUgcm9sZSBleGlzdHMuCnNldCAtZXUKOiAiJHtQT1NUR1JFU19EQjo/UE9TVEdSRVNfREIgaXMgcmVxdWlyZWR9Igo6ICIke1BPU1RHUkVTX1JVTlRJTUVfVVNFUjo/UE9TVEdSRVNfUlVOVElNRV9VU0VSIGlzIHJlcXVpcmVkfSIKOiAiJHtQT1NUR1JFU19SVU5USU1FX1BBU1NXT1JEOj9QT1NUR1JFU19SVU5USU1FX1BBU1NXT1JEIGlzIHJlcXVpcmVkfSIKY2F0ID4gL2RvY2tlci1lbnRyeXBvaW50LWluaXRkYi5kLzEwLWxhdGl0dWRlLXJ1bnRpbWUtdXNlci5zcWwgPDxTUUwKQ1JFQVRFIFVTRVIgJHtQT1NUR1JFU19SVU5USU1FX1VTRVJ9IFdJVEggUEFTU1dPUkQgJyR7UE9TVEdSRVNfUlVOVElNRV9QQVNTV09SRH0nOwpHUkFOVCBDT05ORUNUIE9OIERBVEFCQVNFICIke1BPU1RHUkVTX0RCfSIgVE8gJHtQT1NUR1JFU19SVU5USU1FX1VTRVJ9OwpTUUwKZXhlYyBkb2NrZXItZW50cnlwb2ludC5zaCBwb3N0Z3JlcyAtYyB3YWxfbGV2ZWw9bG9naWNhbCAtYyBtYXhfY29ubmVjdGlvbnM9MzAwIC1jICJsaXN0ZW5fYWRkcmVzc2VzPSoiCg== | base64 -d > /tmp/postgres-start.sh && exec sh /tmp/postgres-start.sh'`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCBjb21tYW5kIGZvciB0aGUgTWlncmF0aW9ucyBzZXJ2aWNlIChiYXNlNjQtZW1iZWRkZWQpLgojIFVwc3RyZWFtIHJ1bnMgbWlncmF0aW9ucyBhcyBhIG9uZS1zaG90IGNvbnRhaW5lciB0aGF0IHRoZSBhcHBzIHdhaXQgb24gd2l0aAojIGRlcGVuZHNfb246IHNlcnZpY2VfY29tcGxldGVkX3N1Y2Nlc3NmdWxseS4gUmFpbHdheSBoYXMgbm8gc3VjaCBvcmRlcmluZyBhbmQgYSBjb250YWluZXIgdGhhdAojIGV4aXRzIG5ldmVyIHJlcG9ydHMgYSBoZWFsdGh5IGRlcGxveW1lbnQsIHNvIHRoaXMgc2VydmljZToKIyAgIDEuIHJldHJpZXMgdGhlIGltYWdlJ3Mgb3duIG1pZ3JhdGlvbiBjb21tYW5kcyB1bnRpbCBQb3N0Z3JlcyBhbmQgQ2xpY2tIb3VzZSBhY2NlcHQgdGhlbQojICAgMi4gd2FpdHMgZm9yIFRlbXBvcmFsIHRvIGxpc3RlbgojICAgMy4gc3RheXMgdXAgYW5zd2VyaW5nIDIwMCBvbiAkUE9SVDogdGhlICJtaWdyYXRpb24gZ2F0ZSIgZXZlcnkgYXBwIHdhaXRzIGZvciBiZWZvcmUgc3RhcnRpbmcKc2V0IC11CjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VEVNUE9SQUxfSE9TVDo/VEVNUE9SQUxfSE9TVCBpcyByZXF1aXJlZH0iCm49MAp1bnRpbCBwbnBtIC0tZmlsdGVyIEBwbGF0Zm9ybS9kYi1wb3N0Z3JlcyBwZzptaWdyYXRlICYmIHBucG0gLS1maWx0ZXIgQHBsYXRmb3JtL2RiLWNsaWNraG91c2UgY2g6dXA7IGRvCiAgbj0kKChuICsgMSkpCiAgaWYgWyAiJG4iIC1nZSA2MCBdOyB0aGVuIGVjaG8gIm1pZ3JhdGlvbnMgc3RpbGwgZmFpbGluZyBhZnRlciAkbiBhdHRlbXB0cywgZ2l2aW5nIHVwIjsgZXhpdCAxOyBmaQogIGVjaG8gImRhdGFzdG9yZXMgbm90IHJlYWR5IG9yIG1pZ3JhdGlvbiBmYWlsZWQgKGF0dGVtcHQgJG4gb2YgNjApLCByZXRyeWluZyBpbiA1cyIKICBzbGVlcCA1CmRvbmUKZWNobyAiUG9zdGdyZXMgYW5kIENsaWNrSG91c2UgbWlncmF0aW9ucyBhcHBsaWVkIgp1bnRpbCBub2RlIC0taW5wdXQtdHlwZT1jb21tb25qcyAtZSAnY29uc3Qgcz1yZXF1aXJlKCJuZXQiKS5jb25uZWN0KDcyMzMscHJvY2Vzcy5lbnYuVEVNUE9SQUxfSE9TVCk7cy5zZXRUaW1lb3V0KDMwMDApO3Mub24oImNvbm5lY3QiLCgpPT5wcm9jZXNzLmV4aXQoMCkpO3Mub24oImVycm9yIiwoKT0+cHJvY2Vzcy5leGl0KDEpKTtzLm9uKCJ0aW1lb3V0IiwoKT0+cHJvY2Vzcy5leGl0KDEpKSc7IGRvCiAgZWNobyAid2FpdGluZyBmb3IgVGVtcG9yYWwgYXQgJFRFTVBPUkFMX0hPU1Q6NzIzMyIKICBzbGVlcCA1CmRvbmUKIyBhdXRvLXNldHVwIHJlZ2lzdGVycyB0aGUgZGVmYXVsdCBuYW1lc3BhY2UgYSBmZXcgc2Vjb25kcyBhZnRlciB0aGUgZnJvbnRlbmQgc3RhcnRzIGxpc3RlbmluZwpzbGVlcCAxNQplY2hvICJtaWdyYXRpb24gZ2F0ZSBvcGVuIG9uIHBvcnQgJFBPUlQiCmV4ZWMgbm9kZSAtLWlucHV0LXR5cGU9Y29tbW9uanMgLWUgJ3JlcXVpcmUoImh0dHAiKS5jcmVhdGVTZXJ2ZXIoKHEscyk9PntzLndyaXRlSGVhZCgyMDAseyJjb250ZW50LXR5cGUiOiJ0ZXh0L3BsYWluIn0pO3MuZW5kKCJtaWdyYXRlZFxuIil9KS5saXN0ZW4oTnVtYmVyKHByb2Nlc3MuZW52LlBPUlQpLCI6OiIpJwo= | base64 -d > /tmp/migrations-start.sh && exec sh /tmp/migrations-start.sh'`
- **Healthcheck:** `/`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCBjb21tYW5kIGZvciBTZWF3ZWVkRlMgKGJhc2U2NC1lbWJlZGRlZCkuIFVwc3RyZWFtJ3MgZG9ja2VyL3NlYXdlZWRmcy9pbml0LnNoCiMgKGNyZWF0ZSB0aGUgYnVja2V0IG9uY2UgdGhlIFMzIGdhdGV3YXkgaXMgdXApIHBsdXMgYW4gczMuanNvbiBpZGVudGl0eSBzbyB0aGUgUzMgQVBJIG5lZWRzCiMgY3JlZGVudGlhbHMgKHVwc3RyZWFtJ3MgYnVuZGxlZCBTZWF3ZWVkRlMgYWNjZXB0cyBhbm9ueW1vdXMgcmVxdWVzdHMpLgpzZXQgLWV1CjogIiR7UzNfQUNDRVNTX0tFWTo/UzNfQUNDRVNTX0tFWSBpcyByZXF1aXJlZH0iCjogIiR7UzNfU0VDUkVUX0tFWTo/UzNfU0VDUkVUX0tFWSBpcyByZXF1aXJlZH0iCkJVQ0tFVD0iJHtTM19CVUNLRVQ6LWxhdGl0dWRlfSIKbWtkaXIgLXAgL2V0Yy9zZWF3ZWVkZnMgL2RhdGEKY2F0ID4gL2V0Yy9zZWF3ZWVkZnMvczMuanNvbiA8PEpTT04KeyJpZGVudGl0aWVzIjpbeyJuYW1lIjoibGF0aXR1ZGUiLCJjcmVkZW50aWFscyI6W3siYWNjZXNzS2V5IjoiJHtTM19BQ0NFU1NfS0VZfSIsInNlY3JldEtleSI6IiR7UzNfU0VDUkVUX0tFWX0ifV0sImFjdGlvbnMiOlsiQWRtaW4iLCJSZWFkIiwiV3JpdGUiLCJMaXN0IiwiVGFnZ2luZyJdfV19CkpTT04KKAogIHVudGlsIGVjaG8gInMzLmJ1Y2tldC5saXN0IiB8IHdlZWQgc2hlbGwgPi9kZXYvbnVsbCAyPiYxOyBkbyBzbGVlcCAyOyBkb25lCiAgaWYgZWNobyAiczMuYnVja2V0Lmxpc3QiIHwgd2VlZCBzaGVsbCB8IGF3ayAne3ByaW50ICQxfScgfCBncmVwIC1xeCAiJEJVQ0tFVCI7IHRoZW4KICAgIGVjaG8gImJ1Y2tldCAkQlVDS0VUIGFscmVhZHkgZXhpc3RzIgogIGVsc2UKICAgIGVjaG8gInMzLmJ1Y2tldC5jcmVhdGUgLW5hbWUgJEJVQ0tFVCIgfCB3ZWVkIHNoZWxsCiAgZmkKKSAmCmV4ZWMgd2VlZCBzZXJ2ZXIgLWRpcj0vZGF0YSAtaXA9IiQoaG9zdG5hbWUgLWkpIiAtdm9sdW1lLm1heD02NCAtczMgLXMzLnBvcnQ9ODMzMyAtczMuY29uZmlnPS9ldGMvc2Vhd2VlZGZzL3MzLmpzb24K | base64 -d > /tmp/seaweedfs-start.sh && exec sh /tmp/seaweedfs-start.sh'`
- **Start command:** `sh -c 'echo IyEvYmluL3NoCiMgUmFpbHdheSBzdGFydCB3cmFwcGVyIGZvciB3ZWIgLyBhcGkgLyBpbmdlc3QgLyB3b3JrZXJzIC8gd29ya2Zsb3dzIChiYXNlNjQtZW1iZWRkZWQpLgojIFN0YW5kcyBpbiBmb3IgY29tcG9zZSdzIGRlcGVuZHNfb246IG1pZ3JhdGlvbnMgKHNlcnZpY2VfY29tcGxldGVkX3N1Y2Nlc3NmdWxseSk6IGJsb2NrIHVudGlsIHRoZQojIE1pZ3JhdGlvbnMgc2VydmljZSBhbnN3ZXJzIChzY2hlbWEgYXBwbGllZCwgVGVtcG9yYWwgcmVhY2hhYmxlKSwgdGhlbiBleGVjIHRoZSBpbWFnZSdzIG93biBDTUQuCnNldCAtZQo6ICIke01JR1JBVElPTlNfVVJMOj9NSUdSQVRJT05TX1VSTCBpcyByZXF1aXJlZH0iCnVudGlsIGN1cmwgLWZzUyAtbyAvZGV2L251bGwgLS1tYXgtdGltZSA1ICIkTUlHUkFUSU9OU19VUkwiOyBkbwogIGVjaG8gIndhaXRpbmcgZm9yIHRoZSBNaWdyYXRpb25zIHNlcnZpY2UgYXQgJE1JR1JBVElPTlNfVVJMIgogIHNsZWVwIDUKZG9uZQpleGVjICIkQCIK | base64 -d > /tmp/wait-migrations.sh && exec sh /tmp/wait-migrations.sh node --enable-source-maps apps/api/dist/server.cjs'`
- **Start command:** `sh -c ': "${PORT:?PORT is required}"; : "${UPSTREAM:?UPSTREAM is required}"; : "${BOOTSTRAP_TOKEN:?BOOTSTRAP_TOKEN is required}"; echo IyBBUEkgR2F0ZXdheTogdGhlIG9ubHkgcHVibGljIGVudHJ5IHRvIHRoZSBMYXRpdHVkZSBBUEkgKHRoZSBBUEkgc2VydmljZSBoYXMgbm8gZG9tYWluKS4KIyBVcHN0cmVhbSBzaGlwcyBQT1NUIC92MS9hY2NvdW50L2Jvb3RzdHJhcCB3aXRoIE5PIGF1dGhlbnRpY2F0aW9uIGFuZCBubyBzd2l0Y2ggdG8gdHVybiBpdCBvZmY6CiMgYW55b25lIHdobyBmaW5kcyB0aGUgVVJMIGdldHMgYSB0ZW1wb3Jhcnkgb3JnYW5pemF0aW9uLCBhIHByb2plY3QgYW5kIGFuIG9yZ2FuaXphdGlvbiB3aWRlIEFQSQojIGtleSwgYW5kIHdpdGggYmlsbGluZyBvZmYgKGV2ZXJ5IHNlbGYtaG9zdCkgY2FuIGluZ2VzdCB3aXRob3V0IGxpbWl0LiBUaGlzIGdhdGV3YXkgcmVmdXNlcyB0aGF0CiMgb25lIHJvdXRlIHVubGVzcyB0aGUgY2FsbGVyIHNlbmRzIHRoZSBYLUJvb3RzdHJhcC1Ub2tlbiBoZWFkZXIuIEV2ZXJ5dGhpbmcgZWxzZSBpcyBwcm94aWVkIHVudG91Y2hlZC4KewoJYXV0b19odHRwcyBvZmYKCWFkbWluIG9mZgoJc2VydmVycyB7CgkJcHJvdG9jb2xzIGgxIGgyYwoJCSMga2VlcCB0aGUgY2xpZW50IElQIFJhaWx3YXkncyBlZGdlIHB1dHMgaW4gWC1Gb3J3YXJkZWQtRm9yICh0aGUgQVBJIHJhdGUgbGltaXRzIHBlciBJUCkKCQl0cnVzdGVkX3Byb3hpZXMgc3RhdGljIHByaXZhdGVfcmFuZ2VzIDEwMC42NC4wLjAvMTAKCX0KfQoKOnskUE9SVH0gewoJQGJvb3RzdHJhcF9kZW5pZWQgewoJCXBhdGggL3YxL2FjY291bnQvYm9vdHN0cmFwIC92MS9hY2NvdW50L2Jvb3RzdHJhcC8qCgkJbm90IGhlYWRlciBYLUJvb3RzdHJhcC1Ub2tlbiB7JEJPT1RTVFJBUF9UT0tFTn0KCX0KCglyb3V0ZSB7CgkJcmVzcG9uZCAvZ2F0ZXdheS1oZWFsdGggIm9rIiAyMDAKCQlyZXNwb25kIEBib290c3RyYXBfZGVuaWVkICJBY2NvdW50IGJvb3RzdHJhcCBpcyBkaXNhYmxlZCBvbiB0aGlzIGluc3RhbmNlLiBDcmVhdGUgQVBJIGtleXMgaW4gdGhlIHdlYiBVSSwgb3Igc2VuZCB0aGUgWC1Cb290c3RyYXAtVG9rZW4gaGVhZGVyLiIgNDAzCgkJcmV2ZXJzZV9wcm94eSB7JFVQU1RSRUFNfSB7CgkJCSMgL3YxL21jcCBzdHJlYW1zIGl0cyByZXNwb25zZXMKCQkJZmx1c2hfaW50ZXJ2YWwgLTEKCQl9Cgl9Cn0K | base64 -d > /etc/caddy/Caddyfile && exec caddy run --config /etc/caddy/Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/gateway-health`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/latitude-ai-agent-observability)
