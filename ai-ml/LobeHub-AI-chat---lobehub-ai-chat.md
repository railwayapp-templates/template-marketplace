# Deploy LobeHub AI chat on Railway

LobeHub AI chat with owner-only sign-up, ParadeDB, Redis and file storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lobehub-ai-chat)

## About

Deploy LobeHub (formerly LobeChat), the open-source AI chat and agent workspace, in its full server-database mode: ParadeDB PostgreSQL for conversations and search, password-protected Redis, and a private Railway Bucket for files. Railway generates every secret; you enter only your email address, and LobeHub creates your owner account with a generated password at first boot.

LobeHub gives you one chat interface for OpenAI, Anthropic, Google, OpenRouter, local and many other model providers, with agents, file and image uploads, knowledge bases and conversation history that follow you across devices. This template runs LobeHub's official `2.3.4` image, pinned by digest and unmodified, with the database, cache and object storage it needs. Migrations run at every boot, and LobeHub's signing keys are generated once and kept across restarts.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LobeHub | `lobehub/lobehub:2.3.4@sha256:33fe4f6721c82dbda67d2d17ec96aeb4c32b3dc8d6611b70c970788353c29959` | Web service |
| LobeHub Redis | `redis:8.10.3-alpine@sha256:7958cfbb9d152f87dadfbc89f1b0b15938f0b81ff8982feb327476f4911935c3` | Database |
| LobeHub PostgreSQL | `paradedb/paradedb:v0.26.8-pg17@sha256:de0f0e0a7552b86843d4f759ca1702e93e05c4c7f7971621d234c76e7d137977` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | LobeHub | 3210 | Port LobeHub listens on. |
| `APP_URL` | LobeHub | - | Public LobeHub URL used for authentication, links and bucket CORS. |
| `HOSTNAME` | LobeHub | :: | Listen on IPv4 and IPv6. |
| `REDIS_URL` | LobeHub | - | Private password-protected Redis for caches, rate limits and short-lived state. |
| `S3_BUCKET` | LobeHub | - | Railway Bucket name. |
| `S3_REGION` | LobeHub | - | Railway Bucket region. |
| `S3_SET_ACL` | LobeHub | 0 | Keep 0: the bucket stays private and LobeHub serves files through presigned URLs. |
| `AUTH_SECRET` | LobeHub | (secret) | Generated Better Auth session-signing secret. |
| `S3_ENDPOINT` | LobeHub | - | Railway Bucket endpoint; browsers upload and read attachments through presigned URLs. |
| `DATABASE_URL` | LobeHub | - | Private ParadeDB PostgreSQL connection string. |
| `S3_ACCESS_KEY_ID` | LobeHub | - | Railway Bucket access key. |
| `KEY_VAULTS_SECRET` | LobeHub | (secret) | Generated 32-byte key (base64) that encrypts provider API keys stored in the database. Changing it makes saved keys unreadable. |
| `AUTH_ALLOWED_EMAILS` | LobeHub | - | Required. Your email address. LobeHub creates the owner account for the first address before it opens its public listener; only listed addresses can register, and LobeHub refuses to start while the list is empty or contains a bare domain. |
| `LOBEHUB_BUCKET_CORS` | LobeHub | 1 | 1 lets the start command allow the app origin in the bucket's CORS rules at every boot; set 0 to manage CORS yourself. |
| `S3_SECRET_ACCESS_KEY` | LobeHub | (secret) | Railway Bucket secret key. |
| `LOBEHUB_OWNER_PASSWORD` | LobeHub | (secret) | Generated owner password (letters and digits). Sign in with it, then change it in LobeHub. The start command uses it once and does not pass it to LobeHub. |
| `LLM_VISION_IMAGE_USE_BASE64` | LobeHub | 1 | Send images to model providers inline instead of as URLs. |
| `REDIS_PASSWORD` | LobeHub Redis | (secret) | Generated Redis password, required by its start command. |
| `POSTGRES_DB` | LobeHub PostgreSQL | lobehub | Database name. |
| `POSTGRES_USER` | LobeHub PostgreSQL | (secret) | Database superuser; migrations create the vector and pg_search extensions. |
| `POSTGRES_PASSWORD` | LobeHub PostgreSQL | (secret) | Generated database password. |

## Configuration

- **Start command:** `/bin/sh -ec "printf %s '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' | base64 -d | gunzip >/tmp/lobehub-start.cjs; exec /bin/node /tmp/lobehub-start.cjs"`
- **Healthcheck:** `/api/version`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -ec 'exec redis-server --save "" --appendonly no --maxmemory 128mb --maxmemory-policy allkeys-lru --requirepass "$REDIS_PASSWORD"'`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/lobehub-ai-chat)
