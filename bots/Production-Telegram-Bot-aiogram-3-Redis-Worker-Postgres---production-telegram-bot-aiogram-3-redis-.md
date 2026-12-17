# Deploy Production Telegram Bot (aiogram 3 + Redis Worker + Postgres) on Railway

Timeout-proof Telegram Bot: IPv4 aiogram 3, Redis worker, Postgres & UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/production-telegram-bot-aiogram-3-redis-)

## About

Production Telegram Bot (aiogram 3 + Redis Worker + Postgres) is a timeout-proof 4-service Python 3.12 Telegram bot architecture built with aiogram 3, FastAPI webhooks, Redis 8, and PostgreSQL 18. It deploys in one click with auto-generated secrets, an IPv4-hardened aiohttp connection pool that prevents `_wait_for_available_connection` timeouts, instant webhook acknowledgment, Dead-Letter Queue retries, and a built-in Recovery Dashboard.

Hosting Production Telegram Bot (aiogram 3 + Redis Worker + Postgres) on Railway provisions a resilient, non-blocking bot infrastructure over Railway private networking: a FastAPI webhook ingress and Admin Dashboard (`bot-api`), a decoupled asynchronous aiogram 3 worker pool (`bot-worker`), managed PostgreSQL 18 storing users and deduplicated Telegram `update_id` audit logs, and managed Redis 8 powering update queues, Dead-Letter Queues, per-user rate limits, and persistent FSM storage. Unlike single-container long-polling bots that freeze with `TelegramNetworkError` or `_wait_for_available_connection`, this stack forces IPv4 connections to `api.telegram.org`, acknowledges Telegram webhooks in milliseconds, and boots cleanly into Setup Mode even before you paste your `@BotFather` token.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| bot-worker | [aymenkani/telegram-bot-production-railway-starter](https://github.com/aymenkani/telegram-bot-production-railway-starter) | Worker |
| Redis | `redis:8.2` | Database |
| bot-api | [aymenkani/telegram-bot-production-railway-starter](https://github.com/aymenkani/telegram-bot-production-railway-starter) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `APP_MODE` | bot-worker | worker | Sets runtime mode to run the decoupled async aiogram 3 worker consuming Telegram updates and broadcasts from Redis. |
| `REDIS_URL` | bot-worker | - | Redis connection string wired over Railway private networking backing update queues, Dead-Letter Queue, FSM storage, and per-user rate limits. |
| `DATABASE_URL` | bot-worker | - | PostgreSQL connection string wired over Railway private networking for user tracking and update status persistence. |
| `TELEGRAM_BOT_TOKEN` | bot-worker | (secret) | telegram bot token |
| `WORKER_CONCURRENCY` | bot-worker | 10 | Maximum concurrent Telegram updates processed in parallel per worker container (1–100). |
| `MAX_UPDATE_ATTEMPTS` | bot-worker | 3 | Maximum retry attempts (1–10) with backoff before routing failing updates to the Dead-Letter Queue (tg:updates:dlq). |
| `BOT_RATE_LIMIT_PER_MIN` | bot-worker | 20 | Maximum messages per minute allowed per Telegram user before flood-limiting (2–300). |
| `TELEGRAM_TIMEOUT_SECONDS` | bot-worker | 30 | Outbound Telegram Bot API HTTP timeout in seconds (5–120) on the IPv4-hardened aiohttp connection pool. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | bot-api | 8080 | HTTP port that Uvicorn binds to on 0.0.0.0 for Railway public domain routing. |
| `APP_MODE` | bot-api | api | Sets runtime mode to run the FastAPI webhook receiver (POST /webhook/telegram), readiness probe (/health), and Operations & Recovery Dashboard (/dashboard). |
| `REDIS_URL` | bot-api | - | Redis connection string wired over Railway private networking for queuing updates, DLQ replay, and broadcast jobs. |
| `DATABASE_URL` | bot-api | - | PostgreSQL connection string wired over Railway private networking storing users and deduplicated update_id logs. |
| `DASHBOARD_PASS` | bot-api | - | Auto-generated 24-character password (minimum 12 characters) protecting /dashboard via constant-time Basic Auth. |
| `DASHBOARD_USER` | bot-api | (secret) | Username required for HTTP Basic Auth on the Bot Operations & Recovery Dashboard (/dashboard). |
| `TELEGRAM_BOT_TOKEN` | bot-api | (secret) | telegram bot token |
| `TELEGRAM_WEBHOOK_SECRET` | bot-api | (secret) | Auto-generated 32-character secret sent to Telegram setWebhook and verified via constant-time X-Telegram-Bot-Api-Secret-Token checks. |
| `TELEGRAM_TIMEOUT_SECONDS` | bot-api | 30 | Outbound Telegram Bot API HTTP timeout in seconds (5–120) on the IPv4-hardened aiohttp session. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Bots · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/production-telegram-bot-aiogram-3-redis-)
