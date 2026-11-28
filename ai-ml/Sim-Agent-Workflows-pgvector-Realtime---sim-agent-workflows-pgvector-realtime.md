# Deploy Sim Agent Workflows + pgvector + Realtime on Railway

Sim AI agent workflow builder with pgvector, Redis, realtime and cron

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sim-agent-workflows-pgvector-realtime)

## About

Sim is an open source workspace for building, deploying and monitoring AI agents and workflows on a visual canvas. This template runs the complete upstream production stack, pinned to one release, with signup closed to everyone except the addresses you allow.

Hosting Sim means running six services that share one database schema: the app, a realtime server, a migration runner, a scheduler, Postgres with pgvector and Redis. This template wires them together with private networking and generated secrets, and orders startup so the app waits for migrations.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `pgvector/pgvector:pg17` | Database |
| Realtime | `ghcr.io/simstudioai/realtime:v0.9.53` | Web service |
| Sim | `ghcr.io/simstudioai/simstudio:v0.9.53` | Web service |
| Cron | `ghcr.io/simstudioai/cron:v0.9.53` | Worker |
| Migrations | `ghcr.io/simstudioai/migrations:v0.9.53` | Worker |
| Redis | `redis:7.4.6-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | simstudio | Database name. |
| `DATABASE_URL` | Postgres | - | Private network connection string (includes the port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser (needed to create the vector extension). |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql, GUI clients and backups). |
| `DATABASE_PRIVATE_URL` | Postgres | - | Private network connection string (same as DATABASE_URL). |
| `PORT` | Realtime | 3002 | Socket.IO server listen port (the server reads PORT). Railway's healthcheck probes $PORT. |
| `REDIS_URL` | Realtime | - | Redis connection string for the room manager and collaborative documents. |
| `DATABASE_URL` | Realtime | - | Postgres (pgvector) connection string over the private network. |
| `ENCRYPTION_KEY` | Realtime | - | Must match the Sim service. The shared database layer reads it for sealed columns. |
| `MIGRATIONS_URL` | Realtime | - | Ready gate. Realtime exits on a schema mismatch at startup, so the start command waits for the Migrations service first. |
| `BETTER_AUTH_URL` | Realtime | - | Base URL for Better Auth. Must equal the app's value. |
| `BETTER_AUTH_SECRET` | Realtime | (secret) | Must match the Sim service so socket tokens issued by the app validate here. |
| `INTERNAL_API_SECRET` | Realtime | (secret) | Must match the Sim service. |
| `NEXT_PUBLIC_APP_URL` | Realtime | - | Public origin of the Sim app. Realtime only accepts socket connections from this origin (CORS). |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Realtime | true | Alpine image: makes private DNS available at startup. |
| `PORT` | Sim | 3000 | Sim listen port. Railway's healthcheck probes $PORT, so keep it equal to the port the Next.js server binds (the server reads PORT). |
| `HOSTNAME` | Sim | 0.0.0.0 | Bind address for the Next.js standalone server. Without it the server binds only the container hostname and the healthcheck never connects. |
| `REDIS_URL` | Sim | - | Redis connection string. Backs live chat and table events (pub/sub has no fallback) and shared caches. |
| `CRON_SECRET` | Sim | (secret) | Bearer token the Cron service uses to trigger scheduled workflows, polling triggers and the outbox. Shared with Cron. |
| `DATABASE_URL` | Sim | - | Postgres (pgvector) connection string over the private network. |
| `ENCRYPTION_KEY` | Sim | - | Encrypts stored credentials and OAuth tokens (64 hex characters). Back it up and never change it, or stored secrets become unreadable. |
| `MIGRATIONS_URL` | Sim | - | Ready gate. The start command waits for this URL, which the Migrations service only serves once the database schema is applied. |
| `OPENAI_API_KEY` | Sim | (secret) | Optional. Server wide OpenAI key for agent blocks and knowledge base embeddings. Users can also bring their own keys in the workspace settings. |
| `BETTER_AUTH_URL` | Sim | - | Base URL for Better Auth. Must equal NEXT_PUBLIC_APP_URL. |
| `SOCKET_SERVER_URL` | Sim | - | Realtime origin the app server calls for workflow change notifications (authenticated with INTERNAL_API_SECRET). |
| `API_ENCRYPTION_KEY` | Sim | - | Dedicated key for encrypting Sim API keys. Back it up and never change it. |
| `BETTER_AUTH_SECRET` | Sim | (secret) | Signs sessions and auth tokens. Shared with the Realtime service. Rotating it signs everyone out. |
| `ANTHROPIC_API_KEY_1` | Sim | (secret) | Optional. Server wide Anthropic key for agent blocks. |
| `INTERNAL_API_SECRET` | Sim | (secret) | Authenticates calls between the app and the Realtime service. Shared with Realtime. |
| `NEXT_PUBLIC_APP_URL` | Sim | - | Public origin of the app. Read at runtime (not baked into the image). Change it together with BETTER_AUTH_URL when you attach a custom domain. |
| `ALLOWED_LOGIN_EMAILS` | Sim | (secret) | Comma separated email addresses allowed to sign up and sign in, for example you@yourcompany.com. Sim has open self registration: without this list anyone who finds the URL can create an account. Add teammates here later, or use ALLOWED_LOGIN_DOMAINS for a whole domain. |
| `DISABLE_REGISTRATION` | Sim | - | Optional. Set to true once every account exists to block all new email, OTP and social signups. |
| `NEXT_PUBLIC_SOCKET_URL` | Sim | - | Realtime (Socket.IO) origin the browser connects to. Read at runtime. Railway cannot route /socket.io on the app hostname to another service, so Realtime has its own domain. |
| `TZ` | Cron | UTC | Time zone for the scheduler. |
| `SIM_URL` | Cron | - | Private URL of the Sim app. The scheduler calls its background job endpoints every minute. |
| `CRON_SECRET` | Cron | (secret) | Must match the Sim service. Without it the scheduler exits and no background job runs. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Cron | true | Alpine image: makes private DNS available at startup. |
| `PORT` | Migrations | 8080 | Port of the ready gate that starts listening only after migrations succeed. Railway's healthcheck probes $PORT. |
| `GATE_HOST` | Migrations | 0.0.0.0 | Bind address of the ready gate. |
| `DATABASE_URL` | Migrations | - | Postgres (pgvector) connection string. The migration creates the vector extension and the schema. |
| `ENCRYPTION_KEY` | Migrations | - | Must match the Sim service. Used to seal account tokens during migration. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Migrations | true | Alpine image: makes private DNS available at startup. |
| `REDIS_URL` | Redis | - | Private network connection string (includes the port). |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Redis | true | Alpine image: makes private DNS available at startup. |

## Configuration

- **Start command:** `docker-entrypoint.sh postgres -c "listen_addresses=*"`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'until curl -fsS -o /dev/null "$MIGRATIONS_URL"; do echo "waiting for the Migrations service to apply the schema"; sleep 3; done; exec bun apps/realtime/src/bootstrap.ts'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'until curl -fsS -o /dev/null "$MIGRATIONS_URL"; do echo "waiting for the Migrations service to apply the schema"; sleep 3; done; exec bun apps/sim/bootstrap.js'`
- **Healthcheck:** `/api/health`
- **Volume:** `/app/apps/sim/uploads`
- **Start command:** `sh -c 'until bun run db:migrate; do echo "migration attempt failed, retrying in 5s"; sleep 5; done; echo "migrations applied, serving the ready gate"; exec bun -e "Bun.serve({port:process.env.PORT,hostname:process.env.GATE_HOST,fetch:()=>new Response()})"'`
- **Healthcheck:** `/`
- **Start command:** `sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --port 6379 --bind :: 0.0.0.0'`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sim-agent-workflows-pgvector-realtime)
