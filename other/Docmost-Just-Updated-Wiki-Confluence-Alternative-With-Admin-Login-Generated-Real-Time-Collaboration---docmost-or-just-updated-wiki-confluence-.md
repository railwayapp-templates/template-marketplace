# Deploy Docmost | (Just Updated) Wiki, Confluence Alternative With Admin Login Generated, Real-Time Collaboration on Railway

Docmost self-hosted wiki, Confluence and Notion alternative, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/docmost-or-just-updated-wiki-confluence-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login and the database and Redis passwords are generated, the server cannot start without them, and the first workspace and its administrator exist before the first request, so nobody can claim the instance through the open setup page. Docmost is a self-hosted collaborative wiki and documentation platform, an open-source alternative to Confluence and Notion with real-time editing, spaces, page history, comments, diagrams and full-text search.

This template runs three services: **docmost**, the official Docmost image (0.97.0) pinned by digest through a thin wrapper, with a volume at `/app/data/storage` that holds page attachments and uploads; **database**, a PostgreSQL 18 instance with a volume at `/var/lib/postgresql` that holds workspaces, spaces, pages, users and search indexes; and **cache**, a Redis 8 instance with a volume at `/data` that holds the websocket state and the job queue. One public domain serves the web interface and the API under `/api/`. The server listens on Railway's injected `PORT` (8080), and `GET /api/health` answers 200 once Postgres and Redis are reachable.

**What the wrapper fixes.** Docmost runs its database migrations only when `NODE_ENV=production`, which the wrapper sets, and it creates the first workspace through a one-time `/api/auth/setup` call that is open to whoever reaches a fresh instance first. The wrapper makes that call itself at boot with the generated `ADMIN_EMAIL` and `ADMIN_PASSWORD`, so the setup page is closed (it answers 403) before the public domain is shared. Railway mounts volumes owned by root, so the wrapper hands the storage volume to uid 1000 and then drops to that user. It builds the database and Redis connection strings from the service variables, and refuses to start without a password of at least 12 characters, a 32-character app secret, and database and Redis credentials. Checked on a Railway deploy: the generated login signs in, a write without it answers 401, and the setup call from a stranger answers 403. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD`. Create a space, invite teammates from the workspace settings, and start writing; everything is stored in PostgreSQL and the storage volume, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `docmost` service)
- Private URL: `http://docmost.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `docmost` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain)
- Auth: `POST /api/auth/login` with a JSON body `{"email","password"}` returns an `authToken` cookie; send that cookie on every other `/api/` call
- Health: `GET /api/health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| docmost | `ghcr.io/bon5co/docmost-railway:0.97.0@sha256:8a4ee37d5db91916990b3be04dce28548d050af83647d5f194a8996b0f482665` | Web service |
| database | `postgres:18-alpine@sha256:ff64c9e3bdf8e2120107d3559de8db314e8305f7e38c5105903c6295876738ff` | Database |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `APP_SECRET` | docmost | (secret) |
| `POSTGRES_USER` | docmost | (secret) |
| `ADMIN_PASSWORD` | docmost | (secret) |
| `REDIS_PASSWORD` | docmost | (secret) |
| `POSTGRES_PASSWORD` | docmost | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data/storage`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data'`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/docmost-or-just-updated-wiki-confluence-)
