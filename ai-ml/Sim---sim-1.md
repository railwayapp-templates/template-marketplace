# Deploy Sim on Railway

Sim AI agent workflows with scheduled runs, sign-in locked to your email

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sim-1)

## About

[Sim](https://github.com/simstudioai/sim) (Apache-2.0) is an open-source builder for AI agent workflows: you connect agent blocks, tools and integrations on a canvas, then run the workflow from its API, a chat, a webhook or a schedule. This template runs Sim v0.9.63 on Railway with everything it needs to run workflows on its own, including scheduled ones.

Sim is five services here, the same split as upstream's Docker Compose file: the Sim app, the realtime server that keeps the canvas live in your browser, a Cron service, Postgres (with pgvector) and Redis. All Sim images are pinned to one release, because the app, realtime and database migrations have to move together; the migrations run as the realtime service's pre-deploy step.

The Cron service is the part that's easy to miss. Sim doesn't run schedules by itself: something has to call the app every minute, and Sim's own docs warn that scheduled workflows stay idle without it. Here upstream's cron image calls the app over Railway's private network with a generated `CRON_SECRET`.

Sign-up is limited to the addresses in `ALLOWED_LOGIN_EMAILS` (the deploy form asks for yours), so nobody else can create an account on your URL. The session, encryption and internal secrets are generated per deploy.

Before publishing I tested it on Railway. A sign-up from another address was refused, and the owner signed up and in. I created an API key, built a workflow with an agent block on `openai/gpt-4o-mini` through OpenRouter, deployed it and ran it through the API; it answered as asked. A second workflow with a one-minute schedule then ran on its own within the minute, started by the Cron service. Then I restarted all five services at once: my first version failed here, because the migrations met the old Postgres while it was shutting down, so the migration step now retries until the database is back. After the restart the owner signed in and both workflows and their runs were still there.

Idle, Sim used about 1.4 GB of RAM, Postgres 0.2 GB and the other three services 0.1 GB together, about $17 a month on Railway's usage pricing before workflows run. That's more than a trial account allows: in an earlier test at 1 GB the app was killed as soon as a workflow ran, so this needs a Hobby plan or higher.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Realtime | `ghcr.io/simstudioai/realtime:v0.9.63` | Web service |
| Cron | `ghcr.io/simstudioai/cron:v0.9.63` | Worker |
| Sim | `ghcr.io/simstudioai/simstudio:v0.9.63` | Web service |
| Postgres | `pgvector/pgvector:pg17` | Database |
| Redis | `redis:7.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Realtime | 3002 | Realtime (Socket.IO) port |
| `REDIS_URL` | Realtime | - | Redis over the private network |
| `DATABASE_URL` | Realtime | - | Postgres over the private network |
| `BETTER_AUTH_URL` | Realtime | - | Must match the app |
| `BETTER_AUTH_SECRET` | Realtime | (secret) | Must match the app |
| `INTERNAL_API_SECRET` | Realtime | (secret) | Must match the app |
| `NEXT_PUBLIC_APP_URL` | Realtime | - | Public URL of the Sim app |
| `TZ` | Cron | UTC | Time zone for the schedule |
| `SIM_URL` | Cron | - | The app over the private network |
| `CRON_SECRET` | Cron | (secret) | Must match the app |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Cron | true | Lets the Alpine-based image resolve Railway private domains |
| `PORT` | Sim | 3000 | Port Railway routes to |
| `SIM_URL` | Sim | - | Open this and sign up with the email in ALLOWED_LOGIN_EMAILS |
| `HOSTNAME` | Sim | :: | Listen on IPv4 and IPv6 so the Cron service can reach the app privately |
| `REDIS_URL` | Sim | - | Redis over the private network |
| `CRON_SECRET` | Sim | (secret) | Authenticates the Cron service's background job calls (generated) |
| `DATABASE_URL` | Sim | - | Postgres over the private network |
| `ENCRYPTION_KEY` | Sim | - | Encrypts stored credentials (generated). Keep it: it can't be changed without losing them |
| `BETTER_AUTH_URL` | Sim | - | Auth base URL, same as NEXT_PUBLIC_APP_URL |
| `STORAGE_PROVIDER` | Sim | local | Uploaded files go to the volume |
| `SOCKET_SERVER_URL` | Sim | - | Realtime over the private network |
| `API_ENCRYPTION_KEY` | Sim | - | Encrypts API keys at rest (generated). Keep it |
| `BETTER_AUTH_SECRET` | Sim | (secret) | Signs sessions (generated) |
| `OPENROUTER_API_KEY` | Sim | (secret) | Optional: an OpenRouter key for agent blocks. OPENAI_API_KEY, ANTHROPIC_API_KEY_1 and others work too |
| `INTERNAL_API_SECRET` | Sim | (secret) | Authenticates calls between the app and realtime (generated) |
| `NEXT_PUBLIC_APP_URL` | Sim | - | Public URL. Change it when you add a custom domain |
| `ALLOWED_LOGIN_EMAILS` | Sim | (secret) | Your email. Only this address can sign up and sign in; add teammates' addresses here, comma-separated |
| `NEXT_PUBLIC_SOCKET_URL` | Sim | - | Realtime address for the browser |
| `NEXT_TELEMETRY_DISABLED` | Sim | 1 | Next.js telemetry off |
| `POSTGRES_DB` | Postgres | simstudio | Database name |
| `DATABASE_URL` | Postgres | - | Connection string over the private network |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |
| `REDIS_PASSWORD` | Redis | (secret) | Redis password (generated) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'chown -R 1001:1001 /app/apps/sim/uploads && exec setpriv --reuid=1001 --regid=1001 --init-groups bun apps/sim/bootstrap.js'`
- **Healthcheck:** `/api/health`
- **Volume:** `/app/apps/sim/uploads`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'exec redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no'`

**Category:** AI/ML · **Tags:** sim, sim-studio, ai-agents, workflows, llm, automation

[View on Railway →](https://railway.com/deploy/sim-1)
