# Deploy Sim Studio | (Just Updated) AI Agent Workflow Builder, Postgres + Redis, Data Survives Redeploys on Railway

Sim Studio: open-source AI agent workflow builder, pgvector Postgres, Redis

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sim-studio-or-just-updated-ai-agent-work)

## About

**Built for an LLM agent to deploy and use.** There is no setup form and nothing to fill in: every secret is generated at deploy time, and the contract below lists the addresses, variable names and one script that signs up, creates an API key and calls the API.

Sim Studio (Sim) is an open-source platform for building and running AI agent workflows. You wire models, tools, knowledge bases and logic blocks together on a visual canvas, then deploy a workflow as an API endpoint, a chat, a schedule or a webhook. It is an open-source alternative to n8n and Zapier for AI agents.

This template runs five services, all pinned by digest to Sim 1.4.4. `simstudio` is the Next.js app with the workflow editor, the API and the web UI, with a volume at its uploads directory. `realtime` is the Socket.IO server that keeps the editor in sync between browsers. `migrations` is a one-shot job that applies the database schema on every deploy and then exits. `postgres` is PostgreSQL 17 with the pgvector extension on a volume, which Sim uses for workflows, users and knowledge-base embeddings. `redis` is Redis 7 on a volume, used for caching and realtime fan-out.

On the first deploy `simstudio` and `realtime` start before the schema exists and restart until `migrations` has finished, so the first boot takes a few minutes. Sign-in uses email and password. The first account you create gets its own workspace.

Registration is open, as in upstream Sim: anyone who can reach the public URL can create an account. After you have created yours, lock the instance by setting `DISABLE_REGISTRATION=true` on the `simstudio` service, or restrict sign-ups with `ALLOWED_LOGIN_EMAILS` (comma separated addresses) or `ALLOWED_LOGIN_DOMAINS`. Railway redeploys the service when you save the variable.

### Agent contract

- Public URL: `NEXT_PUBLIC_APP_URL` (`https://` plus the `simstudio` service's `RAILWAY_PUBLIC_DOMAIN`). The realtime server has its own public address in `NEXT_PUBLIC_SOCKET_URL`.
- Private URL: `http://simstudio.railway.internal:8080` (app) and `http://realtime.railway.internal:8080` (realtime).
- Credentials: `ADMIN_API_KEY` (admin API, generated per deploy). User accounts are created through the sign-up route below; there is no default password. Also generated and not for clients: `BETTER_AUTH_SECRET`, `ENCRYPTION_KEY`, `INTERNAL_API_SECRET`.
- Auth: the admin API (`/api/v1/admin/*`) takes the header `x-admin-key` set to `ADMIN_API_KEY`. The public API (`/api/v1/*`) takes the header `X-API-Key` set to a key created by a signed-in user at `POST /api/users/me/api-keys`. Sign-up and sign-in are `POST /api/auth/sign-up/email` and `POST /api/auth/sign-in/email` with an `Origin` header equal to the public URL.
- Health: `GET /api/health` returns 200 on the app and `GET /health` returns 200 on the realtime server.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| realtime | `ghcr.io/simstudioai/realtime:1.4.4-alpine@sha256:0b820cd8119ae4eff1d832d18fbdcf78848d216e7cc0965d3cf9ad56779616d7` | Web service |
| simstudio | `ghcr.io/simstudioai/simstudio:1.4.4-slim@sha256:959ce48839c4f08b136947eaddb9c5862c98594e4b841f4b2929e5dc9c544d2d` | Web service |
| postgres | `pgvector/pgvector:pg17@sha256:7d0a41464797aeb9862dfdc0bbf1526b82cfd324cdd8036df19e3545f4a9ccb8` | Database |
| migrations | `ghcr.io/simstudioai/migrations:1.4.4-alpine@sha256:23c5bbc62b908edf2943a93d2acca34e8047f379acf2e0d05fd31dbec19759bc` | Worker |
| redis | `redis:7-alpine@sha256:e7723ff73d963f5cc6d9c4643ea3d989527a402a319239054e9472a7fb9219a2` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `BETTER_AUTH_SECRET` | realtime | (secret) |
| `INTERNAL_API_SECRET` | realtime | (secret) |
| `ADMIN_API_KEY` | simstudio | (secret) |
| `BETTER_AUTH_SECRET` | simstudio | (secret) |
| `INTERNAL_API_SECRET` | simstudio | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`
- **Volume:** `/app/apps/sim/uploads`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'cd /app/packages/db && exec bun run db:migrate'`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/sim-studio-or-just-updated-ai-agent-work)
