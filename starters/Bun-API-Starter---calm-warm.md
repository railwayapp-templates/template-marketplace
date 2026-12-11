# Deploy Bun API Starter on Railway

Bun + Hono + Drizzle + PostgreSQL + JWT auth starter. One-click deploy.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/calm-warm)

## About

A production-grade REST API built with Bun, Hono, Drizzle ORM, and PostgreSQL. Comes with JWT auth, rate limiting, health checks, and database migrations. Deploy in one click on Railway and get a running API with PostgreSQL.

This template deploys a Bun application with Hono web framework and Drizzle ORM connected to PostgreSQL. The API includes user registration with Bun's built-in password hashing, JWT-based authentication, protected profile endpoints for reading and updating user info, health checks that verify database connectivity, and rate limiting on auth routes to prevent abuse.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| bun-api-starter | [nhwaani/bun-api-starter](https://github.com/nhwaani/bun-api-starter) | Worker |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `JWT_SECRET` | bun-api-starter | (secret) | - |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Starters · **Languages:** TypeScript

[View on Railway →](https://railway.com/deploy/calm-warm)
