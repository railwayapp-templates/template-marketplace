# Deploy Langfuse v4 + LiteLLM on Railway

LiteLLM gateway: every LLM call traced in Langfuse v4, no code changes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/langfuse-v4-litellm)

## About

LiteLLM is an open-source AI gateway: one OpenAI-compatible API for OpenAI, Anthropic, Gemini, Bedrock, Azure and 100+ other LLM providers, with virtual keys, budgets and spend tracking. Langfuse is the open-source LLM observability platform for tracing, prompt management and evaluations. This template connects them, so every LLM call through the gateway is traced in Langfuse.

The stack has eight parts: the LiteLLM proxy with its own PostgreSQL, and the full Langfuse v4 platform (web app, worker, PostgreSQL, ClickHouse, Redis and a Railway Bucket for storage). They talk over Railway's private network, and every database has a persistent volume.

LiteLLM starts with Langfuse's OpenTelemetry integration enabled and the keys of the Langfuse project created on first boot. Your apps keep using the OpenAI SDK they already have; only the base URL changes, and every request shows up in Langfuse with prompt, response, tokens, cost and latency.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| litellm-postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| ClickHouse | [nick0lay/railway-templates](https://github.com/nick0lay/railway-templates) (root: /solutions/clickhouse/clickhouse) | Database |
| langfuse-worker | `langfuse/langfuse-worker:4.85` | Worker |
| litellm | `litellm/litellm-database:v1.110.3` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| langfuse-web | `langfuse/langfuse:4.85` | Web service |
| Redis | `redis:8.12` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | litellm-postgres | railway | Database name |
| `DATABASE_URL` | litellm-postgres | - | Private connection URL |
| `POSTGRES_USER` | litellm-postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | litellm-postgres | (secret) | Postgres password (generated) |
| `PORT` | ClickHouse | 8123 | HTTP port |
| `CLICKHOUSE_DB` | ClickHouse | default | Database Langfuse uses |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | ClickHouse password (generated) |
| `CLICKHOUSE_IMAGE_TAG` | ClickHouse | - | ClickHouse version. Empty = newest LTS tested with this template (Langfuse v4 needs 25.12 or later) |
| `PORT` | langfuse-worker | 3030 | Port the worker listens on |
| `SALT` | langfuse-worker | - | Shared with langfuse-web (auto-configured) |
| `HOSTNAME` | langfuse-worker | 0.0.0.0 | Listen on all interfaces |
| `DATABASE_URL` | langfuse-worker | - | Postgres connection (auto-configured) |
| `NEXTAUTH_URL` | langfuse-worker | - | Public URL of Langfuse, used in links (auto-configured) |
| `CLICKHOUSE_DB` | langfuse-worker | - | ClickHouse database (auto-configured) |
| `CLICKHOUSE_URL` | langfuse-worker | - | ClickHouse HTTP endpoint (auto-configured) |
| `ENCRYPTION_KEY` | langfuse-worker | - | Shared with langfuse-web (auto-configured) |
| `CLICKHOUSE_USER` | langfuse-worker | (secret) | ClickHouse user (auto-configured) |
| `EMAIL_FROM_ADDRESS` | langfuse-worker | - | Shared with langfuse-web |
| `CLICKHOUSE_PASSWORD` | langfuse-worker | (secret) | ClickHouse password (auto-configured) |
| `SMTP_CONNECTION_URL` | langfuse-worker | - | Shared with langfuse-web |
| `REDIS_CONNECTION_STRING` | langfuse-worker | - | Redis connection; family=0 enables Railway's IPv6 private network |
| `CLICKHOUSE_MIGRATION_URL` | langfuse-worker | - | ClickHouse native endpoint for migrations (auto-configured) |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-worker | false | Single ClickHouse node, no cluster |
| `LANGFUSE_S3_BATCH_EXPORT_BUCKET` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_PREFIX` | langfuse-worker | exports/ | Key prefix inside the bucket |
| `LANGFUSE_S3_BATCH_EXPORT_REGION` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-worker | events/ | Key prefix inside the bucket |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-worker | media/ | Key prefix inside the bucket |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_ENABLED` | langfuse-worker | true | Allow exporting data to the bucket |
| `LANGFUSE_S3_BATCH_EXPORT_ENDPOINT` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_ACCESS_KEY_ID` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | langfuse-worker | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_FORCE_PATH_STYLE` | langfuse-worker | false | Railway Buckets use virtual-hosted-style URLs |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | false | Railway Buckets use virtual-hosted-style URLs |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-worker | false | Railway Buckets use virtual-hosted-style URLs |
| `LANGFUSE_S3_BATCH_EXPORT_EXTERNAL_ENDPOINT` | langfuse-worker | - | Endpoint used in download links (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-worker | (secret) | Railway Bucket (auto-configured) |
| `PORT` | litellm | 4000 | Port the proxy listens on |
| `UI_PASSWORD` | litellm | (secret) | Password for the LiteLLM admin UI (generated) |
| `UI_USERNAME` | litellm | (secret) | Login for the LiteLLM admin UI at /ui |
| `DATABASE_URL` | litellm | - | LiteLLM's own Postgres (auto-configured). Kept separate from Langfuse's database |
| `LANGFUSE_HOST` | litellm | - | Langfuse over the private network (auto-configured) |
| `OPENAI_API_KEY` | litellm | (secret) | Optional. OpenAI key; you can also add provider keys in the UI |
| `LITELLM_SALT_KEY` | litellm | - | Encrypts provider API keys stored in the database (generated). Never change after first deploy |
| `ANTHROPIC_API_KEY` | litellm | (secret) | Optional. Anthropic key; you can also add provider keys in the UI |
| `STORE_MODEL_IN_DB` | litellm | True | Add models and keys in the LiteLLM UI; they are saved in Postgres |
| `LITELLM_MASTER_KEY` | litellm | - | Admin API key for the proxy (generated). Use it to call the API and create virtual keys |
| `LANGFUSE_PUBLIC_KEY` | litellm | - | Langfuse project key from langfuse-web (auto-configured). Traces go to that project |
| `LANGFUSE_SECRET_KEY` | litellm | (secret) | Langfuse project key from langfuse-web (auto-configured) |
| `LITELLM_LOCAL_MODEL_COST_MAP` | litellm | True | Use the model price list bundled in the image instead of downloading it at start |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | langfuse-web | 3000 | Port the web app listens on |
| `SALT` | langfuse-web | - | Salt for API key hashing (generated). Never change after first deploy |
| `HOSTNAME` | langfuse-web | 0.0.0.0 | Listen on all interfaces |
| `DATABASE_URL` | langfuse-web | - | Postgres connection (auto-configured) |
| `NEXTAUTH_URL` | langfuse-web | - | Public URL of Langfuse (auto-configured) |
| `CLICKHOUSE_DB` | langfuse-web | - | ClickHouse database (auto-configured) |
| `CLICKHOUSE_URL` | langfuse-web | - | ClickHouse HTTP endpoint (auto-configured) |
| `ENCRYPTION_KEY` | langfuse-web | - | 256-bit hex key for encrypting stored secrets (generated). Never change after first deploy |
| `CLICKHOUSE_USER` | langfuse-web | (secret) | ClickHouse user (auto-configured) |
| `NEXTAUTH_SECRET` | langfuse-web | (secret) | Session signing secret (generated) |
| `EMAIL_FROM_ADDRESS` | langfuse-web | - | Optional. Sender address for emails, required with SMTP_CONNECTION_URL |
| `AUTH_DISABLE_SIGNUP` | langfuse-web | true | Block public sign-up. Invite teammates from the UI instead. Set to false to allow anyone with the URL to register |
| `CLICKHOUSE_PASSWORD` | langfuse-web | (secret) | ClickHouse password (auto-configured) |
| `SMTP_CONNECTION_URL` | langfuse-web | - | Optional. SMTP URL (smtp://user:pass@host:587) for invite and password-reset emails |
| `LANGFUSE_INIT_ORG_ID` | langfuse-web | railway-org | ID of the organization created on first start |
| `LANGFUSE_INIT_ORG_NAME` | langfuse-web | My Organization | Name of the organization created on first start |
| `LANGFUSE_INIT_USER_NAME` | langfuse-web | Admin | Name of the admin account |
| `REDIS_CONNECTION_STRING` | langfuse-web | - | Redis connection; family=0 enables Railway's IPv6 private network |
| `CLICKHOUSE_MIGRATION_URL` | langfuse-web | - | ClickHouse native endpoint for migrations (auto-configured) |
| `LANGFUSE_INIT_PROJECT_ID` | langfuse-web | railway-project | ID of the project created on first start |
| `LANGFUSE_INIT_USER_EMAIL` | langfuse-web | - | Email of the admin account created on first start. You log in with it |
| `CLICKHOUSE_CLUSTER_ENABLED` | langfuse-web | false | Single ClickHouse node, no cluster |
| `LANGFUSE_INIT_PROJECT_NAME` | langfuse-web | My Project | Name of the project created on first start |
| `LANGFUSE_INIT_USER_PASSWORD` | langfuse-web | (secret) | Password of the admin account (generated; see this variable after deploy) |
| `LANGFUSE_S3_BATCH_EXPORT_BUCKET` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_PREFIX` | langfuse-web | exports/ | Key prefix inside the bucket |
| `LANGFUSE_S3_BATCH_EXPORT_REGION` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_BUCKET` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_PREFIX` | langfuse-web | events/ | Key prefix inside the bucket |
| `LANGFUSE_S3_EVENT_UPLOAD_REGION` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_BUCKET` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_PREFIX` | langfuse-web | media/ | Key prefix inside the bucket |
| `LANGFUSE_S3_MEDIA_UPLOAD_REGION` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_INIT_PROJECT_PUBLIC_KEY` | langfuse-web | - | API public key for your SDK (generated) |
| `LANGFUSE_INIT_PROJECT_SECRET_KEY` | langfuse-web | (secret) | API secret key for your SDK (generated) |
| `LANGFUSE_S3_BATCH_EXPORT_ENABLED` | langfuse-web | true | Allow exporting data to the bucket |
| `LANGFUSE_S3_BATCH_EXPORT_ENDPOINT` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_ENDPOINT` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_ENDPOINT` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_ACCESS_KEY_ID` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_ACCESS_KEY_ID` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_ACCESS_KEY_ID` | langfuse-web | - | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_FORCE_PATH_STYLE` | langfuse-web | false | Railway Buckets use virtual-hosted-style URLs |
| `LANGFUSE_S3_EVENT_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | false | Railway Buckets use virtual-hosted-style URLs |
| `LANGFUSE_S3_MEDIA_UPLOAD_FORCE_PATH_STYLE` | langfuse-web | false | Railway Buckets use virtual-hosted-style URLs |
| `LANGFUSE_S3_BATCH_EXPORT_EXTERNAL_ENDPOINT` | langfuse-web | - | Endpoint used in download links (auto-configured) |
| `LANGFUSE_S3_BATCH_EXPORT_SECRET_ACCESS_KEY` | langfuse-web | (secret) | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_EVENT_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) | Railway Bucket (auto-configured) |
| `LANGFUSE_S3_MEDIA_UPLOAD_SECRET_ACCESS_KEY` | langfuse-web | (secret) | Railway Bucket (auto-configured) |
| `REDISHOST` | Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Redis | 6379 | Redis port |
| `REDISUSER` | Redis | default | Redis user |
| `REDIS_URL` | Redis | - | Private connection URL |
| `REDISPASSWORD` | Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/ping`
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/api/health`
- **Start command:** `/bin/sh -c "echo '{litellm_settings: {callbacks: [langfuse_otel]}}' > /tmp/litellm.yaml && exec docker/prod_entrypoint.sh --config /tmp/litellm.yaml --port $PORT"`
- **Healthcheck:** `/health/liveliness`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/public/health`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --maxmemory-policy noeviction --appendonly yes --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** TypeScript, Shell, Dockerfile, Python, JavaScript

[View on Railway →](https://railway.com/deploy/langfuse-v4-litellm)
