# Deploy n8n (AI starter kit) on Railway

Fair-code workflow automation platform with native AI capabilities.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-ai-starter-kit)

## About

Build AI workflows with n8n, run self-hosted models with Ollama, and search document embeddings with Qdrant. This template extends [n8n (w/ workers)](https://railway.app/template/r2SNX_?referralCode=fKo7dw) with three AI services, including Open WebUI for chatting with models and testing prompts before adding them to a workflow.

![Example AI workflow in n8n](https://raw.githubusercontent.com/n8n-io/self-hosted-ai-starter-kit/main/assets/n8n-demo.gif)

Primary hosts the n8n editor and sends workflow executions to a Redis queue. Worker picks up each execution and calls Ollama for tasks such as summarization, classification, and extraction. For document search, a workflow can generate embeddings, store them in Qdrant, and retrieve relevant passages to include in a model’s prompt. JavaScript and native Python Code nodes run in a separate Runner.

Open WebUI connects to the same Ollama service, so a model you pull once can be used in both chat and n8n workflows. WebUI also uses Qdrant for its own knowledge collections. In n8n, you choose which collection each workflow reads or writes.

### Getting started

1. Open **Open WebUI** and create your admin account. Pull a model that fits the Ollama service’s available memory, then send it a chat message to confirm it works.
2. Open **Primary’s** public URL and create your n8n owner account.
3. Create an **Ollama** credential in n8n with `http://ollama.railway.internal:11434` as the base URL. Add an **Ollama Chat Model** node and select the model you pulled.
4. For vector search, create a **Qdrant** credential with `http://qdrant.railway.internal:6333` as the URL and the value of `QDRANT__SERVICE__API_KEY` from the Qdrant service as the API key. Use the same embedding model when indexing documents and searching them.

These URLs assume the services are named `Ollama` and `Qdrant`. If you rename either service, use the private hostname shown in its Railway settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Worker | `n8nio/n8n:3.4.2` | Worker |
| Primary | `n8nio/n8n:3.4.2` | Web service |
| Runner | `n8nio/runners:3.4.2` | Worker |
| Ollama | `ollama/ollama` | Database |
| Qdrant | `qdrant/qdrant:v1.20.3` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |
| Open WebUI | `ghcr.io/open-webui/open-webui` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Worker | 5678 | - |
| `DB_TYPE` | Worker | postgresdb | - |
| `EXECUTIONS_MODE` | Worker | queue | - |
| `N8N_RUNNERS_MODE` | Worker | external | - |
| `DB_POSTGRESDB_USER` | Worker | (secret) | - |
| `N8N_LISTEN_ADDRESS` | Worker | :: | - |
| `DB_POSTGRESDB_PASSWORD` | Worker | (secret) | - |
| `N8N_RUNNERS_AUTH_TOKEN` | Worker | (secret) | - |
| `N8N_RUNNERS_BROKER_PORT` | Worker | 5679 | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Worker | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Worker | (secret) | - |
| `QUEUE_HEALTH_CHECK_ACTIVE` | Worker | true | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Worker | true | - |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Worker | database | - |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Worker | 45 | - |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | Worker | :: | - |
| `PORT` | Primary | 5678 | - |
| `DB_TYPE` | Primary | postgresdb | - |
| `N8N_PROXY_HOPS` | Primary | 1 | - |
| `EXECUTIONS_MODE` | Primary | queue | - |
| `DB_POSTGRESDB_USER` | Primary | (secret) | - |
| `N8N_LISTEN_ADDRESS` | Primary | :: | - |
| `DB_POSTGRESDB_PASSWORD` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_PASSWORD` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_USERNAME` | Primary | (secret) | - |
| `QUEUE_BULL_REDIS_DUALSTACK` | Primary | true | - |
| `N8N_DEFAULT_BINARY_DATA_MODE` | Primary | database | - |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | Primary | 45 | - |
| `N8N_RUNNERS_AUTH_TOKEN` | Runner | (secret) | - |
| `PORT` | Ollama | 11434 | - |
| `OLLAMA_HOST` | Ollama | [::]:11434 | - |
| `PORT` | Qdrant | 6333 | - |
| `QDRANT__SERVICE__HOST` | Qdrant | :: | - |
| `QDRANT__SERVICE__API_KEY` | Qdrant | (secret) | - |
| `POSTGRES_DB` | Postgres | railway | - |
| `POSTGRES_USER` | Postgres | (secret) | - |
| `POSTGRES_PASSWORD` | Postgres | (secret) | - |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | Open WebUI | 8080 | - |
| `VECTOR_DB` | Open WebUI | qdrant | - |
| `QDRANT_API_KEY` | Open WebUI | (secret) | - |
| `WEBUI_SECRET_KEY` | Open WebUI | (secret) | - |

## Configuration

- **Start command:** `tini -- /docker-entrypoint.sh worker`
- **Healthcheck:** `/healthz/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/tags`
- **Volume:** `/root/.ollama`
- **Healthcheck:** `/readyz`
- **Volume:** `/qdrant/storage`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Volume:** `/app/backend/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/n8n-ai-starter-kit)
