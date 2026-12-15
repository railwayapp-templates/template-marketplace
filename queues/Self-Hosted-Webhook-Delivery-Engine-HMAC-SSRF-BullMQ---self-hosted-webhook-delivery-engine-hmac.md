# Deploy Self-Hosted Webhook Delivery Engine (HMAC + SSRF + BullMQ) on Railway

Outbound webhook engine: HMAC-SHA256, SSRF guard, retries, DLQ & UI.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-webhook-delivery-engine-hmac)

## About

Self-Hosted Webhook Delivery Engine (HMAC + SSRF + BullMQ) is a production-ready 4-service outbound webhook platform (Svix-lite) built with Node.js 22, TypeScript, Express 5, BullMQ, Bull Board, PostgreSQL 18, and Redis 8. It deploys in one click with zero required inputs, Stripe-style HMAC-SHA256 signing, a DNS-resolving SSRF guard, exponential retries, Dead-Letter Queue routing, and a built-in Operations Dashboard with 1-click replay.

Hosting Self-Hosted Webhook Delivery Engine (HMAC + SSRF + BullMQ) on Railway provisions a complete outbound webhook infrastructure over Railway private networking: an HTTP API &amp; Dashboard service (`APP_MODE=api`), an independently scalable BullMQ delivery worker (`APP_MODE=worker`), managed PostgreSQL 18 storing registered endpoints, deliveries, and per-attempt HTTP logs (`webhook_attempts`), and managed Redis 8 powering delivery queues and Dead-Letter Queues (`webhook-dlq`). Every deployment auto-generates `DASHBOARD_PASS` and `ADMIN_API_KEY` secrets and ships with built-in `/sandbox/receiver` and `/sandbox/fail` endpoints so you can verify HMAC-SHA256 signatures, exponential retries, DLQ routing, and 1-click replay in under 60 seconds.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |
| api | [aymenkani/webhook-engine-railway-starter](https://github.com/aymenkani/webhook-engine-railway-starter) | Web service |
| worker | [aymenkani/webhook-engine-railway-starter](https://github.com/aymenkani/webhook-engine-railway-starter) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `PORT` | api | 8080 | HTTP port that the Express 5 server listens on for Railway public domain routing. |
| `APP_MODE` | api | api | Sets runtime mode to run the Express 5 REST API, dark-mode Operations Dashboard (/dashboard), Bull Board (/admin/queues), readiness probe (/health), and built-in sandbox receivers. |
| `REDIS_URL` | api | - | Redis connection string wired over Railway private networking backing BullMQ delivery queues, Dead-Letter Queue, and Bull Board. |
| `DATABASE_URL` | api | - | PostgreSQL connection string wired over Railway private networking storing webhook endpoints, deliveries, and attempt logs. |
| `ADMIN_API_KEY` | api | (secret) | Auto-generated 32-character API key (minimum 16 characters) protecting programmatic /api/v1/ endpoints via the x-api-key header.* |
| `DASHBOARD_PASS` | api | - | Auto-generated 24-character secret password (minimum 12 characters) protecting /dashboard and /admin/queues via constant-time Basic Auth. |
| `DASHBOARD_USER` | api | (secret) | Username required for HTTP Basic Auth on the Operations Dashboard (/dashboard) and Bull Board (/admin/queues). |
| `WEBHOOK_MAX_ATTEMPTS` | api | 5 | Default maximum delivery attempts (1–12) with exponential backoff before routing failed deliveries to the Dead-Letter Queue (webhook-dlq). |
| `APP_MODE` | worker | worker | Sets runtime mode to run the standalone BullMQ webhook delivery worker with DNS-resolving SSRF guard and HMAC-SHA256 signing. |
| `REDIS_URL` | worker | - | Redis connection string wired over Railway private networking for consuming webhook-deliveries and routing exhausted jobs to webhook-dlq. |
| `DATABASE_URL` | worker | - | PostgreSQL connection string wired over Railway private networking to read endpoints and log every delivery attempt. |
| `WEBHOOK_TIMEOUT_MS` | worker | 10000 | Per-attempt outbound HTTP timeout in milliseconds (1000–30000) to prevent slow endpoints from stalling workers. |
| `WORKER_CONCURRENCY` | worker | 10 | Number of concurrent outbound HTTP webhook deliveries per worker container (1–100). |
| `WEBHOOK_MAX_ATTEMPTS` | worker | 5 | Maximum exponential-backoff retry attempts (1–12) for transient 5xx, 429, 408, or network errors before routing to Dead-Letter Queue. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Queues · **Languages:** TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/self-hosted-webhook-delivery-engine-hmac)
