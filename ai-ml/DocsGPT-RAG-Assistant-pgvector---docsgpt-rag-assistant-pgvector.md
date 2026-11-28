# Deploy DocsGPT RAG Assistant + pgvector on Railway

Private AI assistant for your docs: agents, pgvector search, S3 storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docsgpt-rag-assistant-pgvector)

## About

DocsGPT is an open source AI assistant that answers from your own documents. Upload files or crawl websites, chat with cited answers, build agents with tools and schedules, and expose them through a chat widget or an OpenAI compatible API.

Hosting DocsGPT means running its API, a background worker, PostgreSQL and Redis together. This template deploys the official `arc53/docsgpt:1.1.0` image twice (web UI plus API, and the Celery worker), a pgvector PostgreSQL for user data and embeddings, Redis for the task queue, and a private S3 storage service for uploaded files. Upstream ships with no sign-in, so this template turns on token access: every API call needs one generated access token. Embedding models are baked into the image and the default model is the hosted DocsGPT model, so the stack works with zero API keys.

**Plan requirement:** deploy on the Railway Hobby plan or higher. The worker runs the embedding model and needs about 1.5 GB of RAM while it ingests documents. The Trial limit of 1 GB per service is not enough.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg17` | Database |
| Storage | `versity/versitygw:v1.8.0` | Database |
| DocsGPT | `arc53/docsgpt:1.1.0` | Web service |
| Redis | `redis:7-alpine` | Database |
| Worker | `arc53/docsgpt:1.1.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | docsgpt | Database name (user data plus the pgvector documents table). |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (DocsGPT creates the vector, pgcrypto and citext extensions on first boot). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private-network connection string (same as DATABASE_URL). |
| `PORT` | Storage | 9000 | S3 listen port (bound dual stack as :9000). Railway probes $PORT for /health. Private only, no public domain. |
| `ROOT_ACCESS_KEY_ID` | Storage | - | S3 root access key (DocsGPT and the Worker reference this value). |
| `ROOT_SECRET_ACCESS_KEY` | Storage | (secret) | S3 root secret key (DocsGPT and the Worker reference this value). |
| `PORT` | DocsGPT | 7091 | DocsGPT listen port (web UI and API on one port). Railway's healthcheck and edge proxy probe $PORT, so keep it equal to the port in the start command. |
| `API_KEY` | DocsGPT | (secret) | Optional. API key for LLM_PROVIDER (not needed for docsgpt). The Worker references this value. |
| `API_URL` | DocsGPT | - | Public address of this instance. DocsGPT builds agent image, webhook, device pairing and MCP OAuth callback links from it. Update it when you add a custom domain. |
| `LLM_NAME` | DocsGPT | - | Optional. Default model id for the chosen provider. The Worker references this value. |
| `AUTH_TYPE` | DocsGPT | simple_jwt | Access control. simple_jwt = one shared access token (printed in this service's deploy logs as 'Generated Simple JWT Token'). Use oidc for per user accounts. Never unset this on a public domain: without it everyone who has the URL shares one open account. |
| `S3_REGION` | DocsGPT | us-east-1 | Signing region. The Storage service uses us-east-1. |
| `INTERNAL_KEY` | DocsGPT | - | Shared secret the Worker uses to hand finished sources to the API. Required: without it every ingest fails. The Worker references this value. |
| `LLM_PROVIDER` | DocsGPT | docsgpt | Default model provider: docsgpt (hosted model, no key needed), openai, anthropic, google, groq, openrouter, novita or openai_compatible. The Worker references this value. |
| `POSTGRES_URI` | DocsGPT | - | Postgres connection string for user data and, with VECTOR_STORE=pgvector, the vectors. Migrations run automatically on boot. |
| `STORAGE_TYPE` | DocsGPT | s3 | File storage backend. s3 points at the bundled Storage service so uploads written by the API are readable by the Worker. |
| `VECTOR_STORE` | DocsGPT | pgvector | Vector store. pgvector keeps embeddings in the bundled Postgres, so the API and the Worker need no shared disk. |
| `S3_PATH_STYLE` | DocsGPT | true | Path style addressing, required for a self hosted S3 endpoint. |
| `JWT_SECRET_KEY` | DocsGPT | (secret) | Signs the access token. Changing it invalidates the token and prints a new one. The Worker references this value. |
| `S3_BUCKET_NAME` | DocsGPT | docsgpt | Bucket for uploads and attachments. The Storage start command creates it. |
| `CACHE_REDIS_URL` | DocsGPT | - | Redis db 2: LLM answer cache, event streams and task ownership. |
| `DEPLOYMENT_TYPE` | DocsGPT | production | Makes a missing JWT_SECRET_KEY fatal at startup instead of generating a throwaway key on disk. |
| `EMBEDDINGS_NAME` | DocsGPT | ibm-granite/granite-embedding-311m-multilingual-r2 | Embedding model baked into the image (multilingual, 768 dimensions). Must match the Worker. Changing it later requires re-embedding every source. |
| `S3_ENDPOINT_URL` | DocsGPT | - | Private S3 endpoint of the Storage service. |
| `PYTHONUNBUFFERED` | DocsGPT | 1 | Flushes stdout so the access token line shows up in the deploy logs right away. |
| `S3_ACCESS_KEY_ID` | DocsGPT | - | S3 access key (generated on the Storage service). |
| `CELERY_BROKER_URL` | DocsGPT | - | Celery broker (Redis db 0) on the private network. |
| `S3_SECRET_ACCESS_KEY` | DocsGPT | (secret) | S3 secret key (generated on the Storage service). |
| `CELERY_RESULT_BACKEND` | DocsGPT | - | Celery result backend (Redis db 1). |
| `ENCRYPTION_SECRET_KEY` | DocsGPT | (secret) | Seals stored connector, MCP and tool credentials. Never just replace it once credentials are stored (rotate with ENCRYPTION_SECRET_KEY_PREVIOUS). The Worker references this value. |
| `AWS_REQUEST_CHECKSUM_CALCULATION` | DocsGPT | when_required | boto3 setting: send upload checksums only where the S3 API requires them (widest compatibility with S3 compatible servers). |
| `AWS_RESPONSE_CHECKSUM_VALIDATION` | DocsGPT | when_required | boto3 setting: validate download checksums only where required. |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password. DocsGPT and the Worker embed it in their Redis URLs. |
| `API_KEY` | Worker | (secret) | Optional. Follows the API's API_KEY (empty when unset there, which DocsGPT treats as unset). |
| `API_URL` | Worker | - | Private address of the API. The Worker hands finished sources to it here (authenticated with INTERNAL_KEY). |
| `LLM_NAME` | Worker | - | Optional. Follows the API's LLM_NAME (empty when unset there, which DocsGPT treats as unset). |
| `AUTH_TYPE` | Worker | - | Same auth mode as the API. |
| `S3_REGION` | Worker | us-east-1 | Signing region. The Storage service uses us-east-1. |
| `INTERNAL_KEY` | Worker | - | Same worker to API secret as the API. |
| `LLM_PROVIDER` | Worker | - | Same default model provider as the API (used by scheduled agents and source processing). |
| `POSTGRES_URI` | Worker | - | Postgres connection string (user data and pgvector). |
| `STORAGE_TYPE` | Worker | s3 | File storage backend, same bucket as the API. |
| `VECTOR_STORE` | Worker | - | Same vector store as the API. |
| `S3_PATH_STYLE` | Worker | true | Path style addressing, required for a self hosted S3 endpoint. |
| `VERSION_CHECK` | Worker | true | Upstream version check: the Worker sends its version, a random instance id, the Python version and the platform to gptcloud.arc53.com at start and every 7 hours, and logs security advisories. Set false to turn it off. |
| `JWT_SECRET_KEY` | Worker | (secret) | Same signing key as the API (required whenever more than one container runs). |
| `S3_BUCKET_NAME` | Worker | - | Same bucket as the API. |
| `CACHE_REDIS_URL` | Worker | - | Redis db 2: LLM answer cache, event streams and task ownership. |
| `DEPLOYMENT_TYPE` | Worker | production | Makes a missing JWT_SECRET_KEY fatal at startup. |
| `EMBEDDINGS_NAME` | Worker | - | Same embedding model as the API. The Worker runs the model for ingests and for every search. |
| `S3_ENDPOINT_URL` | Worker | - | Private S3 endpoint of the Storage service. |
| `PYTHONUNBUFFERED` | Worker | 1 | Flushes stdout so task logs show up right away. |
| `S3_ACCESS_KEY_ID` | Worker | - | S3 access key (generated on the Storage service). |
| `CELERY_BROKER_URL` | Worker | - | Celery broker (Redis db 0) on the private network. |
| `S3_SECRET_ACCESS_KEY` | Worker | (secret) | S3 secret key (generated on the Storage service). |
| `CELERY_RESULT_BACKEND` | Worker | - | Celery result backend (Redis db 1). |
| `ENCRYPTION_SECRET_KEY` | Worker | (secret) | Same credential sealing key as the API. |
| `AWS_REQUEST_CHECKSUM_CALCULATION` | Worker | when_required | boto3 setting: send upload checksums only where the S3 API requires them. |
| `AWS_RESPONSE_CHECKSUM_VALIDATION` | Worker | when_required | boto3 setting: validate download checksums only where required. |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'mkdir -p /data/docsgpt && exec versitygw --quiet --port :9000 --health /health posix /data'`
- **Healthcheck:** `/health`
- **Volume:** `/data`
- **Start command:** `gunicorn -w 1 -k docsgpt.gunicorn_worker.BoundedDrainUvicornWorker --bind [::]:7091 --timeout 180 --graceful-timeout 120 --keep-alive 5 --worker-tmp-dir /dev/shm --max-requests 5000 --max-requests-jitter 500 --config docsgpt/gunicorn_conf.py docsgpt.asgi:asgi_app`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save 60 1 --dir /data --bind :: 0.0.0.0'`
- **Start command:** `celery -A docsgpt.app.celery worker -l INFO -B -c 2 -Q docsgpt,parsing,embeddings,ingest,analytics`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/docsgpt-rag-assistant-pgvector)
