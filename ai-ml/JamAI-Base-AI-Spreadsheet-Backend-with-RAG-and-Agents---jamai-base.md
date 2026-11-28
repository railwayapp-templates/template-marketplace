# Deploy JamAI Base | AI Spreadsheet Backend with RAG and Agents on Railway

Spreadsheet-style AI pipelines: LLM columns, RAG and chat agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jamai-base)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/jamai-base?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=jamai-base)

[JamAI Base](https://github.com/EmbeddedLLM/JamAIBase) is an open-source backend for AI apps that you build like a spreadsheet. Each table column can be an input, an LLM prompt that references other columns, a Python snippet, or a retrieval step over your documents. Adding a row runs the whole pipeline. Action Tables chain prompts and code, Knowledge Tables embed your files for RAG, and Chat Tables are agents with memory. Everything you click together in the UI is also an API, with Python and TypeScript SDKs. This template runs the full open-source stack, behind a password, with your own model keys.

The stack is eleven services. Three are JamAI's own code, built from a pinned upstream commit, and the rest are pinned stock images:

- **Gateway** (Caddy) is the only public service. The UI needs a username and password. The API needs a Bearer token. JamAI Base OSS has no login of its own, so without this gate anyone with the URL could spend your model credits.
- **Frontend** is the SvelteKit UI.
- **Owl** is the API.
- **Starling** is Owl's Celery worker for background jobs.
- **Postgres** (upstream's image with pgroonga and pgvectorscale) stores tables, rows and vectors.
- **Redis** holds the cache, locks and the job queue.
- **ClickHouse** records usage meters: tokens, storage and egress.
- **MinIO** stores uploaded files.
- **Gotenberg** converts Office and HTML files to PDF for document parsing.
- **Kopi** runs Python code columns in a sandbox.
- **OTel** is a small OpenTelemetry collector that accepts Owl's telemetry.

Upstream's Docker Compose has 16 services. This template leaves out pgbouncer, the VictoriaMetrics and VictoriaLogs stack (nothing in the app reads it) and Docling. Docling is a GPU image, and the default PDF reader is a vision model instead.

**Resources.** Measured idle footprint is about 3.4 GB across all services. Most of it is the Kopi code sandbox (~1.1 GB, a Python runtime kept warm), Owl (~0.9 GB) and Starling (~0.6 GB); everything else is small. Use the Hobby plan or higher.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Gotenberg | `gotenberg/gotenberg:8.39.0` | Worker |
| Postgres | `ghcr.io/embeddedllm/jamaibase/postgres:20250305` | Database |
| MinIO | `pgsty/silo:RELEASE.2026-08-06T00-00-00Z` | Database |
| ClickHouse | [two-workspaces/jamaibase](https://github.com/two-workspaces/jamaibase) (root: /clickhouse) | Database |
| Kopi | `ghcr.io/embeddedllm/v8-kopi/v8-kopi@sha256:4da92c972ac1b721fff213da65cfb8fde9278c4abdadee90b6ec0e150e5cf2fe` | Worker |
| Redis | `redis:8.10.2-alpine` | Database |
| Frontend | [two-workspaces/jamaibase](https://github.com/two-workspaces/jamaibase) (root: /frontend) | Worker |
| Starling | [two-workspaces/jamaibase](https://github.com/two-workspaces/jamaibase) (root: /owl) | Worker |
| Owl | [two-workspaces/jamaibase](https://github.com/two-workspaces/jamaibase) (root: /owl) | Worker |
| Gateway | [two-workspaces/jamaibase](https://github.com/two-workspaces/jamaibase) (root: /gateway) | Web service |
| OTel | [two-workspaces/jamaibase](https://github.com/two-workspaces/jamaibase) (root: /otel) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Gotenberg | 3000 | Port Gotenberg listens on - leave as is |
| `POSTGRES_DB` | Postgres | jamaibase_owl | Postgres database |
| `POSTGRES_USER` | Postgres | (secret) | Postgres user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated Postgres password |
| `MINIO_BUCKET` | MinIO | file | Bucket for uploaded files, created on boot |
| `MINIO_ROOT_USER` | MinIO | (secret) | MinIO access key |
| `MINIO_ROOT_PASSWORD` | MinIO | (secret) | Auto-generated MinIO secret key |
| `CLICKHOUSE_DB` | ClickHouse | jamaibase_owl | ClickHouse database |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse user |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Auto-generated ClickHouse password |
| `PORT` | Kopi | 3000 | Port Kopi listens on - leave as is |
| `MAX_SIZE_BYTES` | Kopi | 20971520 | Largest code payload Kopi accepts |
| `MAX_CONCURRENT_EXECUTIONS` | Kopi | 1 | Python code cells run at once. Each worker keeps a Pyodide runtime in memory (~1.1 GB); extra cells queue |
| `PORT` | Frontend | 4000 | Port the frontend listens on - leave as is |
| `ORIGIN` | Frontend | - | Public URL of the app |
| `OWL_URL` | Frontend | - | Owl API on the private network |
| `AUTH_SECRET` | Frontend | (secret) | Session secret required by the frontend's auth library |
| `FRONTEND_PORT` | Frontend | 4000 | Must match PORT |
| `OWL_DB_PATH` | Starling | - | Postgres connection (pgroonga + pgvectorscale) |
| `OWL_API_HOST` | Starling | - | Owl, which Starling waits for on boot |
| `OWL_FILE_DIR` | Starling | - | Bucket for uploaded files |
| `OWL_REDIS_HOST` | Starling | - | Redis for cache, locks and the Celery queue |
| `OWL_S3_ENDPOINT` | Starling | - | MinIO on the private network |
| `OWL_VLM_MODEL_ID` | Starling | openai/gpt-4o-mini | Vision model that reads PDFs and Office files for Knowledge Tables. Must match the ID of a chat model with image input you added under Models |
| `OWL_CLICKHOUSE_DB` | Starling | - | ClickHouse database |
| `OWL_GOTENBERG_URL` | Starling | - | Gotenberg converts Office and HTML files to PDF |
| `OWL_ENCRYPTION_KEY` | Starling | - | Same key as Owl |
| `OWL_FILE_PROXY_URL` | Starling | - | Public host that signed file links point at |
| `OWL_GEMINI_API_KEY` | Starling | (secret) | Optional: Gemini key, set before first boot |
| `OWL_OPENAI_API_KEY` | Starling | (secret) | Optional: OpenAI key for the organization, set before first boot (you can add keys in the UI later) |
| `OWL_CLICKHOUSE_HOST` | Starling | - | ClickHouse for usage meters |
| `OWL_CLICKHOUSE_USER` | Starling | (secret) | ClickHouse user |
| `OWL_S3_ACCESS_KEY_ID` | Starling | - | MinIO access key |
| `OWL_ANTHROPIC_API_KEY` | Starling | (secret) | Optional: Anthropic key, set before first boot |
| `OWL_OPENROUTER_API_KEY` | Starling | (secret) | Optional: OpenRouter key, set before first boot |
| `OWL_OPENTELEMETRY_HOST` | Starling | - | OpenTelemetry collector |
| `OWL_CLICKHOUSE_PASSWORD` | Starling | (secret) | ClickHouse password |
| `OWL_S3_SECRET_ACCESS_KEY` | Starling | (secret) | MinIO secret key |
| `OWL_CODE_EXECUTOR_ENDPOINT` | Starling | - | Kopi runs Python code columns in a sandbox |
| `PORT` | Owl | 6969 | Port Owl listens on - leave as is |
| `OWL_DB_PATH` | Owl | - | Postgres connection (pgroonga + pgvectorscale) |
| `OWL_WORKERS` | Owl | 1 | API worker processes; each adds ~300 MB |
| `OWL_FILE_DIR` | Owl | - | Bucket for uploaded files |
| `OWL_REDIS_HOST` | Owl | - | Redis for cache, locks and the Celery queue |
| `OWL_S3_ENDPOINT` | Owl | - | MinIO on the private network |
| `OWL_VLM_MODEL_ID` | Owl | openai/gpt-4o-mini | Vision model that reads PDFs and Office files for Knowledge Tables. Must match the ID of a chat model with image input you added under Models |
| `OWL_CLICKHOUSE_DB` | Owl | - | ClickHouse database |
| `OWL_GOTENBERG_URL` | Owl | - | Gotenberg converts Office and HTML files to PDF |
| `OWL_ENCRYPTION_KEY` | Owl | - | Encrypts provider keys and code-column secrets. Never change it after saving keys |
| `OWL_FILE_PROXY_URL` | Owl | - | Public host that signed file links point at |
| `OWL_GEMINI_API_KEY` | Owl | (secret) | Optional: Gemini key, set before first boot |
| `OWL_OPENAI_API_KEY` | Owl | (secret) | Optional: OpenAI key for the organization, set before first boot (you can add keys in the UI later) |
| `OWL_CLICKHOUSE_HOST` | Owl | - | ClickHouse for usage meters |
| `OWL_CLICKHOUSE_USER` | Owl | (secret) | ClickHouse user |
| `OWL_S3_ACCESS_KEY_ID` | Owl | - | MinIO access key |
| `OWL_ANTHROPIC_API_KEY` | Owl | (secret) | Optional: Anthropic key, set before first boot |
| `OWL_OPENROUTER_API_KEY` | Owl | (secret) | Optional: OpenRouter key, set before first boot |
| `OWL_OPENTELEMETRY_HOST` | Owl | - | OpenTelemetry collector |
| `OWL_CLICKHOUSE_PASSWORD` | Owl | (secret) | ClickHouse password |
| `OWL_S3_SECRET_ACCESS_KEY` | Owl | (secret) | MinIO secret key |
| `OWL_CODE_EXECUTOR_ENDPOINT` | Owl | - | Kopi runs Python code columns in a sandbox |
| `PORT` | Gateway | 8080 | Port Caddy listens on - leave as is |
| `OWL_HOST` | Gateway | - | Owl API on the private network |
| `FRONTEND_HOST` | Gateway | - | Frontend on the private network |
| `JAMAI_PASSWORD` | Gateway | (secret) | Password for the JamAI Base UI. JamAI Base OSS has no login of its own; this gate is what keeps strangers out |
| `JAMAI_USERNAME` | Gateway | (secret) | Username for the JamAI Base UI |
| `JAMAI_API_TOKEN` | Gateway | (secret) | Bearer token for the API and SDKs (Authorization: Bearer <token>) |

## Configuration

- **Healthcheck:** `/health`
- **Start command:** `docker-entrypoint.sh postgres -c max_locks_per_transaction=512 -c pgroonga.enable_wal_resource_manager=on -c shared_preload_libraries=pgroonga_wal_resource_manager,pg_stat_statements`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/bash -c "(until mc alias set local http://127.0.0.1:9000 $MINIO_ROOT_USER $MINIO_ROOT_PASSWORD >/dev/null 2>&1; do sleep 1; done; mc mb --ignore-existing local/$MINIO_BUCKET) & exec /usr/bin/docker-entrypoint.sh server /data --address :9000"`
- **Volume:** `/data`
- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c "chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --appendonly yes --protected-mode no"`
- **Healthcheck:** `/project`
- **Start command:** `/bin/bash -c "until curl -sf http://$OWL_API_HOST:6969/api/health >/dev/null; do echo Waiting for Owl; sleep 3; done; exec uv run celery -A owl.entrypoints.starling worker --loglevel=warning --max-memory-per-child 1048576 --concurrency=2 --beat"`
- **Healthcheck:** `/api/health`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/jamai-base)
