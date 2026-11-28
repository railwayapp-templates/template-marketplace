# Deploy Sub2API on Railway

Sub2API: share Claude, Codex and Gemini subscriptions as one API gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sub2api-gateway)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/sub2api-gateway?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=sub2api-gateway)

[Sub2API](https://github.com/Wei-Shaw/sub2api) is an open-source AI API gateway built around subscriptions. You connect Claude (Claude Code / Pro / Max), OpenAI Codex and Gemini accounts, by OAuth or API key, and Sub2API pools them behind one endpoint that speaks the Anthropic, OpenAI and Gemini APIs. You hand out your own API keys, each with a balance, quota, rate limits and model groups, and it keeps sticky sessions, account scheduling and per-key usage and billing. This template runs a pinned Sub2API release on Postgres and Redis, configured from variables instead of the setup wizard.

Three services: Sub2API, Postgres (users, keys, accounts, usage) and Redis (scheduling, sessions, rate limits). Sub2API keeps its generated config and install lock on a volume at `/app/data`.

Sub2API normally starts with a setup wizard that anyone who finds the URL can complete. This template uses its auto-setup instead: the admin account comes from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, the wizard is locked from the first boot, and public sign-up stays closed. `JWT_SECRET` and `TOTP_ENCRYPTION_KEY` are fixed variables, so restarts don't log everyone out or make saved 2FA and payment secrets unreadable.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Sub2API | `weishaw/sub2api:0.2.19` | Web service |
| Redis | `redis:8.10.2-alpine` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Sub2API | UTC | Time zone for usage stats and logs, e.g. Europe/Berlin |
| `PORT` | Sub2API | 8080 | Railway routing port - leave as is |
| `RUN_MODE` | Sub2API | standard | standard: full billing and quotas; simple: personal use without balances |
| `AUTO_SETUP` | Sub2API | true | Configure from these variables instead of the setup wizard - leave as is |
| `JWT_SECRET` | Sub2API | (secret) | Signs login sessions - auto-generated |
| `REDIS_HOST` | Sub2API | - | Redis host - leave as is |
| `REDIS_PORT` | Sub2API | 6379 | Redis port - leave as is |
| `ADMIN_EMAIL` | Sub2API | - | Admin login email, created on first boot so the setup page is never open to strangers |
| `SERVER_HOST` | Sub2API | 0.0.0.0 | Listen address - leave as is |
| `SERVER_MODE` | Sub2API | release | Gin mode - leave as is |
| `SERVER_PORT` | Sub2API | 8080 | Port Sub2API listens on - leave as is |
| `DATABASE_HOST` | Sub2API | - | Postgres host - leave as is |
| `DATABASE_PORT` | Sub2API | 5432 | Postgres port - leave as is |
| `DATABASE_USER` | Sub2API | (secret) | Postgres user - leave as is |
| `ADMIN_PASSWORD` | Sub2API | (secret) | Admin password, set on first boot only - copy it from here to log in, then change it in Sub2API |
| `REDIS_PASSWORD` | Sub2API | (secret) | Redis password - leave as is |
| `DATABASE_DBNAME` | Sub2API | - | Postgres database - leave as is |
| `DATABASE_SSLMODE` | Sub2API | disable | Private network, no TLS needed - leave as is |
| `DATABASE_PASSWORD` | Sub2API | (secret) | Postgres password - leave as is |
| `TOTP_ENCRYPTION_KEY` | Sub2API | - | Encrypts 2FA and payment secrets (64 hex chars) - auto-generated; never change it |
| `REDIS_PASSWORD` | Redis | (secret) | Auto-generated Redis password |
| `POSTGRES_DB` | Postgres | sub2api | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Start command:** `/bin/sh -c "rm -rf /data/lost+found && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --maxmemory-policy noeviction --appendonly yes --dir /data"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sub2api-gateway)
