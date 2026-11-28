# Deploy LobeHub 2.3 AI Chat Workspace (Postgres, Redis, SearXNG, S3) on Railway

Multi-model AI chat with private login, knowledge base, web search, files.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lobehub-23-ai-chat-workspace-postgres-re)

## About

LobeHub (formerly LobeChat) is an open-source AI chat workspace: one interface for OpenAI, Anthropic, Gemini, OpenRouter, Ollama and dozens of other model providers, with agents, a knowledge base, file chat, plugins and web search. This template runs LobeHub 2.3 with its full server stack and a private login.

LobeHub 2.x is a Next.js server backed by PostgreSQL. It stores users, chats, agents and knowledge bases in Postgres (ParadeDB image, which adds the `pg_search` full-text and `pgvector` extensions LobeHub's migrations require), caches in Redis, keeps uploaded files in S3-compatible storage and queries a private SearXNG instance for web search.

Login uses LobeHub's built-in Better Auth. This template never starts with open registration: it creates the owner account from your e-mail and a generated password before the site goes online, and only the addresses or domains you allow can sign up later. Model API keys are optional; every user can also add their own keys in Settings.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| SearXNG | [baranberkay96/lobehub-railway](https://github.com/baranberkay96/lobehub-railway) (branch: main) (root: /services/searxng) | Worker |
| Postgres | `paradedb/paradedb:0.27.0-pg17@sha256:8fb8cafe24cd8eb59a9a3daea5a14d7e4d92219734c829351d094368cc693319` | Database |
| LobeHub | [baranberkay96/lobehub-railway](https://github.com/baranberkay96/lobehub-railway) (branch: main) (root: /services/lobehub) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL used by LobeHub (cache, rate limits, presigned URL cache). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `PORT` | SearXNG | 8080 | SearXNG port (private only). |
| `GRANIAN_HOST` | SearXNG | :: | Listen on IPv4 and IPv6 (private network). |
| `SEARXNG_SECRET` | SearXNG | (secret) | SearXNG server secret. |
| `SEARXNG_BASE_URL` | SearXNG | - | Internal base URL (instance is private-only). |
| `POSTGRES_DB` | Postgres | lobechat | Database LobeHub uses. |
| `DATABASE_URL` | Postgres | - | Private connection URL. |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. |
| `PORT` | LobeHub | 3210 | Port LobeHub listens on. |
| `APP_URL` | LobeHub | - | Public URL of LobeHub. Change it when you add a custom domain. |
| `REDIS_TLS` | LobeHub | 0 | Plain Redis on the private network. |
| `REDIS_URL` | LobeHub | - | Redis for caches and rate limits. |
| `S3_BUCKET` | LobeHub | - | Railway Bucket name. |
| `S3_REGION` | LobeHub | - | Bucket region. |
| `S3_SET_ACL` | LobeHub | 0 | The Bucket stays private; files are served through presigned URLs. |
| `AUTH_SECRET` | LobeHub | (secret) | Better Auth session secret. Changing it logs everyone out. |
| `S3_ENDPOINT` | LobeHub | - | Railway Bucket endpoint (files, images, knowledge base). |
| `SEARXNG_URL` | LobeHub | - | Private SearXNG used by the web-search tool. |
| `DATABASE_URL` | LobeHub | - | ParadeDB/Postgres connection (private network). |
| `REDIS_PREFIX` | LobeHub | lobechat | Key prefix in Redis. |
| `GOOGLE_API_KEY` | LobeHub | (secret) | Optional. Server-wide Google Gemini key. |
| `OPENAI_API_KEY` | LobeHub | (secret) | Optional. Server-wide OpenAI key; users can also add their own keys in Settings. |
| `S3_ACCESS_KEY_ID` | LobeHub | - | Bucket access key. |
| `ANTHROPIC_API_KEY` | LobeHub | (secret) | Optional. Server-wide Anthropic key. |
| `KEY_VAULTS_SECRET` | LobeHub | (secret) | Encrypts the API keys users store in LobeHub. Never change it after the first start. |
| `OPENROUTER_API_KEY` | LobeHub | (secret) | Optional. Server-wide OpenRouter key. |
| `AUTH_ALLOWED_EMAILS` | LobeHub | - | Extra e-mails or domains allowed to sign up, comma-separated (e.g. teammate@example.com,example.com). The owner e-mail is always allowed. |
| `LOBEHUB_ADMIN_EMAIL` | LobeHub | - | Owner e-mail. The owner account is created on the first start; only this address (plus AUTH_ALLOWED_EMAILS) may sign up. |
| `S3_ENABLE_PATH_STYLE` | LobeHub | 0 | Railway Buckets use virtual-hosted-style URLs. |
| `S3_SECRET_ACCESS_KEY` | LobeHub | (secret) | Bucket secret key. |
| `LOBEHUB_ADMIN_PASSWORD` | LobeHub | (secret) | Owner password (8-64 characters). Changing it resets the owner password on the next start. |
| `LLM_VISION_IMAGE_USE_BASE64` | LobeHub | 1 | Send images to models inline (the Bucket is private). |

## Configuration

- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/healthz`
- **Start command:** `/bin/sh -c "unset PGPORT; exec docker-entrypoint.sh postgres -c listen_addresses='*' -c shared_preload_libraries=pg_search,pg_cron,pg_stat_statements"`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/version`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Tags:** lobehub, lobechat, ai-chat, chatgpt-alternative, llm · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/lobehub-23-ai-chat-workspace-postgres-re)
