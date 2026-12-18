# Deploy Hindsight - self-hosted Mem0 and Zep alternative on Railway

AI agent memory with API, MCP and UI. Needs an LLM API key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hindsight-self-hosted-mem0-and-zep-alter)

## About

Hindsight gives your AI agent a long-term memory. Your agent sends it what happened ("Anna works in Berlin and likes short answers"). Later it asks what it knows ("Where does Anna work?") and gets the facts that matter back. It is an open-source, self-hosted alternative to Mem0 and Zep, so your agent's memory stays in your own database.

Hindsight is an open-source (MIT) agent memory system by Vectorize. Agents store memories (retain), search them (recall) and reason over them (reflect). Slow work like fact extraction and consolidation runs in the background, so this template gives it a separate worker service. Postgres with pgvector stores the memories and also works as the task queue, so you do not need Redis.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hindsight Worker | `ghcr.io/vectorize-io/hindsight-api:1.3.2` | Worker |
| Hindsight UI | `ghcr.io/vectorize-io/hindsight-control-plane:1.3.2` | Web service |
| Hindsight API | `ghcr.io/vectorize-io/hindsight-api:1.3.2` | Web service |
| Postgres | `pgvector/pgvector:1.0.0-pg18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Hindsight Worker | 8889 | Port of the worker health endpoint (private). |
| `HINDSIGHT_API_LLM_MODEL` | Hindsight Worker | - | Same model as the API. |
| `HINDSIGHT_API_LOG_LEVEL` | Hindsight Worker | info | Log level: debug, info, warning or error. |
| `HINDSIGHT_API_WORKER_ID` | Hindsight Worker | worker-1 | Unique id for this worker. Use a different id for each replica. |
| `HINDSIGHT_API_LLM_API_KEY` | Hindsight Worker | (secret) | Same LLM key as the API. |
| `HINDSIGHT_API_DATABASE_URL` | Hindsight Worker | - | Same database as the API. Postgres is also the task queue. |
| `HINDSIGHT_API_LLM_BASE_URL` | Hindsight Worker | - | Same endpoint as the API. |
| `HINDSIGHT_API_LLM_PROVIDER` | Hindsight Worker | - | Same LLM provider as the API. |
| `HINDSIGHT_API_PRIVATE_HOST` | Hindsight Worker | - | The worker waits for the API on this host before it starts, so migrations finish first. |
| `HINDSIGHT_API_WORKER_HTTP_PORT` | Hindsight Worker | 8889 | Port of the worker health and metrics endpoint. |
| `HINDSIGHT_API_RERANKER_PROVIDER` | Hindsight Worker | - | Must match the API. |
| `HINDSIGHT_API_EMBEDDINGS_PROVIDER` | Hindsight Worker | - | Must match the API. |
| `HINDSIGHT_API_RUN_MIGRATIONS_ON_STARTUP` | Hindsight Worker | false | The API runs the migrations. The worker does not. |
| `PORT` | Hindsight UI | 9999 | Port of the UI. The public domain points here. |
| `HINDSIGHT_CP_PORT` | Hindsight UI | 9999 | Port the UI server listens on. |
| `HINDSIGHT_CP_HOSTNAME` | Hindsight UI | 0.0.0.0 | Bind address of the UI. |
| `HINDSIGHT_CP_ACCESS_KEY` | Hindsight UI | - | Password for the web UI, generated for you. Copy it after deploy to sign in. |
| `HINDSIGHT_CP_DATAPLANE_API_KEY` | Hindsight UI | (secret) | API key the UI sends to the API. |
| `HINDSIGHT_CP_DATAPLANE_API_URL` | Hindsight UI | - | The UI calls the API on the private network. |
| `PORT` | Hindsight API | 8888 | Port of the API. The public domain points here. |
| `HINDSIGHT_API_HOST` | Hindsight API | 0.0.0.0 | Bind address of the API. |
| `HINDSIGHT_API_PORT` | Hindsight API | 8888 | Port of the API. |
| `HINDSIGHT_API_LLM_MODEL` | Hindsight API | - | Optional. Model name. Empty uses the Hindsight default for the provider. |
| `HINDSIGHT_API_LOG_LEVEL` | Hindsight API | info | Log level: debug, info, warning or error. |
| `HINDSIGHT_API_LLM_API_KEY` | Hindsight API | (secret) | REQUIRED. Paste your LLM key here (OpenAI by default: platform.openai.com/api-keys). Hindsight does not start without it. |
| `HINDSIGHT_API_MCP_ENABLED` | Hindsight API | true | MCP server at /mcp/{bank_id}/ with the same bearer key. |
| `HINDSIGHT_API_DATABASE_URL` | Hindsight API | - | Postgres with pgvector, on the private network. |
| `HINDSIGHT_API_LLM_BASE_URL` | Hindsight API | - | Optional. Custom OpenAI-compatible endpoint (OpenRouter, LiteLLM, your own server). |
| `HINDSIGHT_API_LLM_PROVIDER` | Hindsight API | openai | Who your LLM key is from: openai, anthropic, gemini, groq or openrouter. Keep openai for an OpenAI key. |
| `HINDSIGHT_API_TENANT_API_KEY` | Hindsight API | (secret) | Your Hindsight API key, generated for you. Copy it after deploy to connect your agent (REST or MCP). |
| `HINDSIGHT_API_WORKER_ENABLED` | Hindsight API | false | Background tasks run in the Hindsight Worker service, not in the API. |
| `HINDSIGHT_API_TENANT_EXTENSION` | Hindsight API | hindsight_api.extensions.builtin.tenant:ApiKeyTenantExtension | Turns on API key auth for the REST API and MCP. Do not remove it: the API domain is public. |
| `HINDSIGHT_API_RERANKER_PROVIDER` | Hindsight API | local | local runs the reranker inside the container. |
| `HINDSIGHT_API_EMBEDDINGS_PROVIDER` | Hindsight API | local | local runs the embedding model inside the container. Do not change it after you store memories. |
| `HINDSIGHT_API_RUN_MIGRATIONS_ON_STARTUP` | Hindsight API | true | The API runs the database migrations at start. The worker does not. |
| `POSTGRES_DB` | Postgres | hindsight | Database name. |
| `POSTGRES_USER` | Postgres | (secret) | Database user. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for each deploy. |

## Configuration

- **Start command:** `bash -c "until (exec 3<>/dev/tcp/${HINDSIGHT_API_PRIVATE_HOST}/8888) 2>/dev/null; do echo Waiting for Hindsight API to finish migrations; sleep 3; done; exec hindsight-worker"`
- **Healthcheck:** `/health/live`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Volume:** `/var/lib/postgresql`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hindsight-self-hosted-mem0-and-zep-alter)
