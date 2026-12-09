# Deploy NestJS 11 + BullMQ Worker + Bull Board + PostgreSQL + Redis on Railway

NestJS 11 API & BullMQ worker with Bull Board, DLQ, Postgres & Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nestjs-11-bullmq-worker-bull-board-postg)

## About

NestJS 11 + BullMQ Worker + Bull Board + PostgreSQL + Redis is a production-ready 4-service backend starter template built with TypeScript, NestJS 11, BullMQ v5, Bull Board, Drizzle ORM, PostgreSQL 18, and Redis 8. It deploys in one click with zero required inputs, auto-generated secrets, isolated API and Worker containers, Dead-Letter Queue routing, and OpenAPI Swagger docs.

Hosting NestJS 11 + BullMQ Worker + Bull Board + PostgreSQL + Redis on Railway provisions a complete production queue architecture over Railway private networking: an HTTP API service (`APP_MODE=api`), an independently scalable BullMQ Worker service (`APP_MODE=worker`), managed PostgreSQL 18 for persistent job audit history (`job_runs`), and managed Redis 8 for BullMQ queues and Dead-Letter Queues (`tasks-dlq`). Every deployment automatically generates a unique `BULL_BOARD_PASS` Basic Auth password along with database and Redis credentials, so you can open `/docs` to enqueue test jobs (including retries and DLQ demos) and monitor live execution in `/admin/queues` within 60 seconds.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| api | [aymenkani/nestjs-bullmq-railway-starter](https://github.com/aymenkani/nestjs-bullmq-railway-starter) (root: /) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| worker | [aymenkani/nestjs-bullmq-railway-starter](https://github.com/aymenkani/nestjs-bullmq-railway-starter) (root: /) | Worker |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `API_KEY` | api | (secret) | Optional static API key to protect POST /api/v1/jobs via the x-api-key header. Leave blank for open demo access via Swagger /docs. |
| `APP_MODE` | api | api | Sets the NestJS runtime mode. Keep set to api to run the HTTP server, OpenAPI Swagger docs (/docs), health endpoint (/health), and Bull Board dashboard (/admin/queues). |
| `REDIS_URL` | api | - | Redis connection string wired automatically over Railway private networking for BullMQ job queues (tasks), Dead-Letter Queue (tasks-dlq), and Bull Board. |
| `CORS_ORIGINS` | api | - | Optional comma-separated list of allowed frontend origins (e.g. https://app.example.com) for authenticated CORS requests. Leave empty to disable cross-origin access. |
| `DATABASE_URL` | api | - | PostgreSQL connection string wired automatically over Railway private networking to store job_runs audit records and idempotency keys. |
| `BULL_BOARD_PASS` | api | - | Auto-generated secret password (minimum 12 characters) used with constant-time Basic Auth to protect the Bull Board dashboard at /admin/queues. |
| `BULL_BOARD_USER` | api | (secret) | Username required for HTTP Basic Auth when accessing the Bull Board queue monitoring dashboard at /admin/queues. |
| `JOB_MAX_ATTEMPTS` | api | 3 | Maximum number of automatic exponential-backoff retry attempts before a failing BullMQ job is routed to the Dead-Letter Queue (tasks-dlq). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `APP_MODE` | worker | worker | Sets the NestJS runtime mode to worker, booting the standalone BullMQ consumer process without an HTTP listener. |
| `REDIS_URL` | worker | - | Redis connection string wired automatically over Railway private networking for consuming BullMQ tasks jobs and forwarding exhausted jobs to tasks-dlq. |
| `DATABASE_URL` | worker | - | PostgreSQL connection string wired automatically over Railway private networking so the worker persists job status transitions, results, and error logs into job_runs. |
| `JOB_MAX_ATTEMPTS` | worker | 3 | Maximum retry attempts before the worker marks a job as dead_letter in PostgreSQL and forwards its payload to the Dead-Letter Queue (tasks-dlq). |
| `WORKER_CONCURRENCY` | worker | 5 | Number of concurrent BullMQ jobs this worker instance processes in parallel (1–50). Scale horizontally by adding worker replicas or increase for I/O-bound workloads. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Starters · **Languages:** TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/nestjs-11-bullmq-worker-bull-board-postg)
