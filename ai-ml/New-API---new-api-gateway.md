# Deploy New API on Railway

AI gateway, One API fork: one key for OpenAI, Claude, Gemini; usage, quotas

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/new-api-gateway)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/new-api-gateway?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=new-api-gateway)

[New API](https://github.com/QuantumNous/new-api) is the open-source AI gateway: one OpenAI-, Claude- and Gemini-compatible endpoint in front of 40+ providers (OpenAI, Anthropic, Google, Azure, AWS Bedrock, DeepSeek, OpenRouter, Ollama and more). You add provider keys once as channels, then hand out your own API keys with quotas, model limits and usage tracking. It grew out of One API. This template runs a pinned New API release on Postgres, with your admin account created on first boot.

Two services: New API and Postgres, which holds users, keys, channels, logs and usage.

New API ships with its setup page open, and whoever fills it in first becomes the root user. On a public domain that could be a stranger. This template claims setup the moment the server starts, using `NEW_API_ADMIN_USERNAME` and `NEW_API_ADMIN_PASSWORD`, and turns off public sign-up, so only accounts you create can use your gateway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| New API | [two-workspaces/new-api](https://github.com/two-workspaces/new-api) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | newapi | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `TZ` | New API | UTC | Time zone for logs and usage charts, e.g. Europe/Berlin |
| `PORT` | New API | 3000 | Port New API listens on - leave as is |
| `SQL_DSN` | New API | - | Postgres connection - leave as is |
| `CRYPTO_SECRET` | New API | (secret) | Encrypts stored data - auto-generated; keep it with your backups and never change it |
| `SESSION_SECRET` | New API | (secret) | Signs login sessions - auto-generated |
| `ERROR_LOG_ENABLED` | New API | true | Keep failed upstream requests in the logs page |
| `BATCH_UPDATE_ENABLED` | New API | true | Batch usage writes to the database to cut load |
| `MEMORY_CACHE_ENABLED` | New API | true | Cache users, tokens and channels in memory (no Redis needed for one instance) |
| `NEW_API_ADMIN_PASSWORD` | New API | (secret) | Admin password, set on first boot only - copy it from here to log in, then change it in New API |
| `NEW_API_ADMIN_USERNAME` | New API | (secret) | Admin username (12 characters max), created on first boot so the setup page is never open to strangers |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/new-api-gateway)
