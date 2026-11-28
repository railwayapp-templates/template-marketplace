# Deploy DocsGPT Assistant on Railway

DocsGPT document Q&A with a Celery worker, pgvector, a bucket and a login

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docsgpt-assistant)

## About

DocsGPT is an open-source assistant that answers questions from your own documents. Upload PDFs, Word files, Markdown, web pages, spreadsheets or slides, and DocsGPT splits and embeds them, retrieves the passages that match each question and answers with citations. It also builds agents and prompts on top of those sources.

The template runs DocsGPT 1.1.0 from the official image, pinned by digest, as an API with the web UI and a separate Celery worker that parses, chunks and embeds every upload with a local embedding model, so documents are never sent out for embedding. Embeddings live in PostgreSQL with pgvector, uploaded files in a private Railway Bucket shared by the API and the worker, and the task queue in Redis with an append-only file. A Caddy gateway is the only public service: sign in as admin with the generated password from the gateway's DOCSGPT_PASSWORD variable, and the browser stays signed in for 30 days. Answers come from DocsGPT's free hosted model by default, which receives your questions and the retrieved passages; set LLM_PROVIDER and API_KEY to use OpenAI, Anthropic, Google, Groq, OpenRouter or your own OpenAI-compatible server.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DocsGPT Worker | `arc53/docsgpt:1.1.0@sha256:761de60b3d1a683c9a2537d3b194b6858b6726934fd7f80f95b99aa87f466fbb` | Worker |
| DocsGPT | `arc53/docsgpt:1.1.0@sha256:761de60b3d1a683c9a2537d3b194b6858b6726934fd7f80f95b99aa87f466fbb` | Worker |
| DocsGPT PostgreSQL | `pgvector/pgvector:0.8.7-pg16@sha256:484e838076e04939d27d3e176e91c86eea96236126023be8d3059761122e579f` | Database |
| DocsGPT Gateway | `caddy:2.11.9-alpine@sha256:003a97808e781aa9f7e75cc2f43d34d461099031faf5e20faefb9f61126836f0` | Web service |
| DocsGPT Redis | `redis:8.10.3@sha256:1f88291b4c57bdf249f02eb085a8669889b2d2954e91d4de5118a5da6b78dd53` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `API_URL` | DocsGPT Worker | - | The API's public address, from DocsGPT. |
| `S3_REGION` | DocsGPT Worker | - | Railway Bucket region. |
| `INTERNAL_KEY` | DocsGPT Worker | - | The API's internal key. |
| `LLM_PROVIDER` | DocsGPT Worker | - | The API's model provider. |
| `POSTGRES_URI` | DocsGPT Worker | - | PostgreSQL connection URI, built from DocsGPT PostgreSQL. |
| `STORAGE_TYPE` | DocsGPT Worker | s3 | s3: uploaded files live in the bucket the API and worker share. Keep it. |
| `URL_STRATEGY` | DocsGPT Worker | backend | backend: downloads stream through DocsGPT, so the bucket stays private. |
| `VECTOR_STORE` | DocsGPT Worker | pgvector | pgvector: embeddings live in DocsGPT PostgreSQL. Keep it. |
| `S3_PATH_STYLE` | DocsGPT Worker | false | false uses virtual-hosted bucket URLs, which Railway Buckets expect. |
| `VERSION_CHECK` | DocsGPT Worker | false | true lets the worker check gptcloud.arc53.com for security advisories (sends version and a random instance ID). |
| `JWT_SECRET_KEY` | DocsGPT Worker | (secret) | The API's signing key. |
| `S3_BUCKET_NAME` | DocsGPT Worker | - | Railway Bucket name. |
| `WORKER_API_URL` | DocsGPT Worker | - | The API's private address, where the worker hands over finished work. |
| `CACHE_REDIS_URL` | DocsGPT Worker | - | Redis database 2, the cache. Built from DocsGPT Redis. |
| `DEPLOYMENT_TYPE` | DocsGPT Worker | production | production makes a missing JWT_SECRET_KEY fatal. Keep it. |
| `S3_ENDPOINT_URL` | DocsGPT Worker | - | Railway Bucket endpoint. |
| `S3_ACCESS_KEY_ID` | DocsGPT Worker | - | Railway Bucket access key. |
| `CELERY_BROKER_URL` | DocsGPT Worker | - | Redis database 0, the Celery broker. Built from DocsGPT Redis. |
| `S3_SECRET_ACCESS_KEY` | DocsGPT Worker | (secret) | Railway Bucket secret key. |
| `CELERY_RESULT_BACKEND` | DocsGPT Worker | - | Redis database 1, Celery results. Built from DocsGPT Redis. |
| `ENCRYPTION_SECRET_KEY` | DocsGPT Worker | (secret) | The API's credential encryption key. |
| `CELERY_WORKER_CONCURRENCY` | DocsGPT Worker | 2 | Worker processes. Each one loads the embedding model (about 1 GB). |
| `PORT` | DocsGPT | 7091 | Port the API and web UI listen on (private). Keep 7091. |
| `API_URL` | DocsGPT | - | Public address DocsGPT uses for links it hands out (the gateway's domain). |
| `S3_REGION` | DocsGPT | - | Railway Bucket region. |
| `INTERNAL_KEY` | DocsGPT | - | Shared secret the worker uses to hand finished work to the API. Generated. |
| `LLM_PROVIDER` | DocsGPT | docsgpt | Model provider: docsgpt (DocsGPT's hosted model, no key), openai, anthropic, google, groq, openrouter or novita. Set the matching API key on this service and on the worker. |
| `POSTGRES_URI` | DocsGPT | - | PostgreSQL connection URI, built from DocsGPT PostgreSQL. |
| `STORAGE_TYPE` | DocsGPT | s3 | s3: uploaded files live in the bucket the API and worker share. Keep it. |
| `URL_STRATEGY` | DocsGPT | backend | backend: downloads stream through DocsGPT, so the bucket stays private. |
| `VECTOR_STORE` | DocsGPT | pgvector | pgvector: embeddings live in DocsGPT PostgreSQL. Keep it. |
| `S3_PATH_STYLE` | DocsGPT | false | false uses virtual-hosted bucket URLs, which Railway Buckets expect. |
| `VERSION_CHECK` | DocsGPT | false | true lets the worker check gptcloud.arc53.com for security advisories (sends version and a random instance ID). |
| `JWT_SECRET_KEY` | DocsGPT | (secret) | Signs DocsGPT's internal tokens and links. Generated. |
| `S3_BUCKET_NAME` | DocsGPT | - | Railway Bucket name. |
| `CACHE_REDIS_URL` | DocsGPT | - | Redis database 2, the cache. Built from DocsGPT Redis. |
| `DEPLOYMENT_TYPE` | DocsGPT | production | production makes a missing JWT_SECRET_KEY fatal. Keep it. |
| `S3_ENDPOINT_URL` | DocsGPT | - | Railway Bucket endpoint. |
| `S3_ACCESS_KEY_ID` | DocsGPT | - | Railway Bucket access key. |
| `CELERY_BROKER_URL` | DocsGPT | - | Redis database 0, the Celery broker. Built from DocsGPT Redis. |
| `S3_SECRET_ACCESS_KEY` | DocsGPT | (secret) | Railway Bucket secret key. |
| `CELERY_RESULT_BACKEND` | DocsGPT | - | Redis database 1, Celery results. Built from DocsGPT Redis. |
| `ENCRYPTION_SECRET_KEY` | DocsGPT | (secret) | Encrypts stored tool and connector credentials. Generated; never change it once credentials are stored. |
| `POSTGRES_DB` | DocsGPT PostgreSQL | docsgpt | Database name. |
| `POSTGRES_USER` | DocsGPT PostgreSQL | (secret) | Database user. |
| `POSTGRES_PASSWORD` | DocsGPT PostgreSQL | (secret) | Database password. Generated; read only when the volume is first initialized. |
| `PORT` | DocsGPT Gateway | 8080 | Port the gateway listens on; the public domain targets it. Keep 8080. |
| `DOCSGPT_PASSWORD` | DocsGPT Gateway | (secret) | Password for the gateway login (HTTP Basic). Generated; 16 characters to 72 bytes. |
| `DOCSGPT_UPSTREAM` | DocsGPT Gateway | - | Private DocsGPT address the gateway forwards to. |
| `DOCSGPT_USERNAME` | DocsGPT Gateway | (secret) | User name for the gateway login. |
| `GATEWAY_SESSION_DAYS` | DocsGPT Gateway | 30 | Days a browser stays signed in after one gateway login. |
| `GATEWAY_SESSION_SECRET` | DocsGPT Gateway | (secret) | Value of the gateway's session cookie. Generated; change it to sign every browser out. |
| `REDIS_PASSWORD` | DocsGPT Redis | (secret) | Redis password. Generated. |

## Configuration

- **Start command:** `/bin/bash -ec "printf %s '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' | base64 -d | gunzip >/tmp/docsgpt-start.sh; exec /bin/bash /tmp/docsgpt-start.sh worker"`
- **Start command:** `/bin/bash -ec "printf %s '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' | base64 -d | gunzip >/tmp/docsgpt-start.sh; exec /bin/bash /tmp/docsgpt-start.sh api"`
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec "printf %s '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' | base64 -d | gunzip >/tmp/gateway-start.sh; exec /bin/sh /tmp/gateway-start.sh"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/bash -c 'chown redis:redis "$RAILWAY_VOLUME_MOUNT_PATH" && chmod 700 "$RAILWAY_VOLUME_MOUNT_PATH" && exec docker-entrypoint.sh redis-server - --appendonly yes --save 60 1 --dir "$RAILWAY_VOLUME_MOUNT_PATH" <<< "requirepass \"$REDIS_PASSWORD\""'`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/docsgpt-assistant)
