# Deploy NestJS API (Redis) on Railway

Secure, blank NestJS API with rate limiting and auto-ban on Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nestjs-api-redis)

## About

A secure, blank NestJS API starter that deploys the API and Redis in one click. It is designed for people who build with AI coding agents: it ships with an `AGENTS.md` that tells Claude Code, Codex, Cursor and other agents how the project works and how to extend it.

This template deploys two services: a NestJS 12 API and a Redis instance. Redis stores rate-limit counters and bans so they are shared and survive restarts. There is no database service, so you do not pay for one you do not use. To store data, add `DATABASE_URL` in the API's Variables (Supabase, Neon or any Postgres). Leave it empty to run without a database.

What is included:

- Rate limiting and auto-ban of abusive clients and vulnerability scanners ([nestjs-shield](https://github.com/yassinos-coder/nestjs-shield)), backed by Redis with an in-memory fallback if Redis is unreachable
- Input sanitization (HTML and script stripping) and strict validation on every request
- Helmet security headers, HTTP parameter pollution protection and gzip compression
- Environment variables validated at startup, so a bad config fails fast
- Structured JSON logs with authorization headers redacted
- Interactive API docs at `/docs` (off in production unless `SWAGGER_ENABLED=true`)
- A `/health` endpoint used for Railway healthchecks
- A `demo` folder with working examples of every library, plus tests and linting with security rules

The template is blank on purpose: no login system, users or payments are built in. Clone the repository, open it with your coding agent and describe what you want to build.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nestjs-api-railway-template | [Yassinos-coder/nestjs-api-railway-template](https://github.com/Yassinos-coder/nestjs-api-railway-template) | Web service |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `NODE_ENV` | nestjs-api-railway-template | production | Runtime mode. Keep as production (turns off the /docs page and dev logging). |
| `REDIS_URL` | nestjs-api-railway-template | - | Connection to the Redis service in this template. Used for shared rate-limit counters and bans. Do not change. |
| `DATABASE_SSL` | nestjs-api-railway-template | true | Set to true for hosted databases that require SSL, such as Supabase or Neon. Only used if you add DATABASE_URL. |
| `SHIELD_TRUST_PROXY` | nestjs-api-railway-template | cloudflare | How the app finds the real visitor IP behind Railway. Keep as cloudflare. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Starters · **Languages:** TypeScript, JavaScript

[View on Railway →](https://railway.com/deploy/nestjs-api-redis)
