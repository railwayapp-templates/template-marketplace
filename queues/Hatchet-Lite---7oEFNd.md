# Deploy Hatchet Lite on Railway

Durable task queue and workflow engine for background jobs and AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/7oEFNd)

## About

Hatchet is an open-source (MIT) platform for background tasks and durable workflows, built on Postgres. Workers written with the Python, TypeScript, Go or Ruby SDKs pick up tasks with retries, timeouts, concurrency and rate limits, cron schedules and event triggers, while a dashboard shows every run with its logs, inputs and outputs. It is a self-hosted alternative to Celery, BullMQ, Temporal, Inngest and Trigger.dev.

This template deploys the latest Hatchet Lite, the official single-container edition with the engine, REST API and dashboard, backed by Railway Postgres 18. It works out of the box and is safe to leave on the public internet:

- **No default login.** The admin account is created from `ADMIN_EMAIL` and a randomly generated `ADMIN_PASSWORD` (see the hatchet-lite service's Variables tab). Public sign-up is turned off.
- **Keys survive redeploys.** Hatchet's generated encryption keys and config live on a Railway volume at `/config`, so API tokens keep working after every restart and upgrade.
- **Workers can connect from anywhere.** A Railway TCP proxy publishes Hatchet's gRPC port (7077), and every API token you create already carries that address.
- **Postgres only.** Queues, run history and pub/sub all run on Postgres, so there is no RabbitMQ or Redis to pay for.

### Getting started

1. Deploy, then open the hatchet-lite service's public URL.
2. Log in with your `ADMIN_EMAIL` and the generated `ADMIN_PASSWORD` from the Variables tab.
3. Go to **Settings → API Tokens** and create a token.
4. Start a worker with two environment variables:

```bash
HATCHET_CLIENT_TOKEN=
HATCHET_CLIENT_TLS_STRATEGY=none
```

The worker appears on the Workers page within seconds. Trigger a task from your code or the dashboard and the run turns green.

**Workers on Railway:** to keep worker traffic on Railway's private network, also set `HATCHET_CLIENT_HOST_PORT=hatchet-lite.railway.internal:7077` on the worker service. This is recommended for production because the public TCP proxy carries gRPC without TLS (workers still authenticate with their token).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| hatchet-lite | `ghcr.io/hatchet-dev/hatchet/hatchet-lite:latest` | TCP service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `PORT` | hatchet-lite | 8888 | HTTP port for the dashboard and REST API |
| `ADMIN_NAME` | hatchet-lite | Admin | - |
| `SERVER_URL` | hatchet-lite | - | Public dashboard URL, embedded in API tokens |
| `ADMIN_EMAIL` | hatchet-lite | - | Email you will log in to the Hatchet dashboard with |
| `ADMIN_PASSWORD` | hatchet-lite | (secret) | Generated admin password. Copy it from here after deploying |
| `SERVER_GRPC_PORT` | hatchet-lite | 7077 | - |
| `SERVER_ALLOW_SIGNUP` | hatchet-lite | false | Keeps public sign-up off so only the admin can log in |
| `SERVER_GRPC_INSECURE` | hatchet-lite | true | - |
| `SERVER_MSGQUEUE_KIND` | hatchet-lite | postgres | - |
| `SERVER_GRPC_BIND_ADDRESS` | hatchet-lite | 0.0.0.0 | - |
| `SERVER_AUTH_COOKIE_INSECURE` | hatchet-lite | false | - |
| `SERVER_GRPC_BROADCAST_ADDRESS` | hatchet-lite | - | Public gRPC address workers connect to (Railway TCP proxy) |
| `SERVER_AUTH_SET_EMAIL_VERIFIED` | hatchet-lite | true | - |
| `SERVER_INTERNAL_CLIENT_INTERNAL_GRPC_BROADCAST_ADDRESS` | hatchet-lite | localhost:7077 | - |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/ready`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 7077
- **Volume:** `/config`

**Category:** Queues

[View on Railway →](https://railway.com/deploy/7oEFNd)
