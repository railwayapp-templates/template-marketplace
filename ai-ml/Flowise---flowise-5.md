# Deploy Flowise on Railway

Flowise AI agent builder, owner account set at deploy, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/flowise-5)

## About

Flowise is an open-source visual builder for AI agents, chatbots and RAG pipelines. You connect LLMs, prompts, vector stores, tools and agents on a canvas, test them in the chat panel, and run them as a REST API or an embeddable chat widget. It works with OpenAI, Anthropic, Google, Ollama and many other providers.

Flowise is a Node.js app that stores flows, the owner account and encrypted credentials in a database and keeps uploaded files on disk. In production it needs PostgreSQL, a persistent volume, fixed secrets so credentials stay readable and logins survive restarts, and an owner account that only you can use. Flowise 3 creates that account on the first visit, so a fresh public instance can be claimed by whoever opens it first.

This template creates the owner account at deploy with your email and a generated password, and runs Flowise with PostgreSQL over Railway's private network, a volume for files, generated secrets and a pinned, tested version.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| flowise | `flowiseai/flowise:3.1.4` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database name |
| `DATABASE_URL` | Postgres | - | Private connection URL |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Postgres password (generated) |
| `PORT` | flowise | 3000 | Port Flowise listens on |
| `APP_URL` | flowise | - | Public URL of this service (auto-configured). Also turns on secure login cookies |
| `LOG_PATH` | flowise | /data/logs | Log files, on the volume |
| `LOG_LEVEL` | flowise | info | Log level |
| `ADMIN_EMAIL` | flowise | - | Email for the owner account, created on first start. You log in with it |
| `DATABASE_HOST` | flowise | - | Postgres over the private network (auto-configured) |
| `DATABASE_NAME` | flowise | - | Postgres database |
| `DATABASE_PORT` | flowise | - | Postgres port |
| `DATABASE_TYPE` | flowise | postgres | Store flows, users and credentials in Postgres |
| `DATABASE_USER` | flowise | (secret) | Postgres user |
| `ADMIN_PASSWORD` | flowise | (secret) | Owner password (generated). Read it here after deploy |
| `SECRETKEY_PATH` | flowise | (secret) | Key files, on the volume |
| `BLOB_STORAGE_PATH` | flowise | /data/storage | Uploaded files, on the volume |
| `DATABASE_PASSWORD` | flowise | (secret) | Postgres password (auto-configured) |
| `TOKEN_HASH_SECRET` | flowise | (secret) | Hashes invite and reset tokens (generated) |
| `FLOWISE_SETUP_BODY` | flowise | - | Creates the owner account on first start so nobody else can claim the instance. Do not change |
| `JWT_AUTH_TOKEN_SECRET` | flowise | (secret) | Signs login tokens (generated) |
| `EXPRESS_SESSION_SECRET` | flowise | (secret) | Signs sessions (generated) |
| `JWT_REFRESH_TOKEN_SECRET` | flowise | (secret) | Signs refresh tokens (generated) |
| `DISABLE_FLOWISE_TELEMETRY` | flowise | true | Turn off Flowise's usage telemetry |
| `FLOWISE_SECRETKEY_OVERWRITE` | flowise | (secret) | Encrypts saved credentials (generated). Never change after first deploy, or saved credentials can't be decrypted |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "(until curl -sf http://127.0.0.1:$PORT/api/v1/ping >/dev/null; do sleep 2; done; echo owner-setup HTTP $(curl -s -o /dev/null -w %{http_code} -X POST -H Content-Type:application/json --data-raw $FLOWISE_SETUP_BODY http://127.0.0.1:$PORT/api/v1/account/register)) & exec flowise start"`
- **Healthcheck:** `/api/v1/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/flowise-5)
