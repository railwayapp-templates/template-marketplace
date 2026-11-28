# Deploy Engram | (Just Updated) AI Agent Memory Server for MCP, Token Auth, Postgres on Railway

Engram Cloud: persistent memory sync server for AI coding agents, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/engram-or-just-updated-ai-agent-memory-s)

## About

**Built for an LLM agent to deploy and use.** There is no setup form and nothing to fill in: the access token is generated at deploy time, and the contract below lists every address, variable name and one script that proves a write and a read work.

Engram is a persistent memory system for AI coding agents. Agents save decisions, bug fixes and conventions as observations during a session and recall them in later sessions. Engram Cloud is its server mode: a sync API with a web dashboard that keeps one shared memory for several machines or several agents, stored in PostgreSQL.

This template runs two services. `engram` is the official `ghcr.io/gentleman-programming/engram` 3.6.1 image, pinned by digest, started with `engram cloud serve` on Railway's injected port. `postgres` is PostgreSQL 17 on an attached volume, so every saved memory survives redeploys. The server creates its own schema on first boot.

Every sync route needs the bearer token from `ENGRAM_CLOUD_TOKEN`. The dashboard accepts the same token on its login page and then sets a session cookie. The token and the signing secret are generated per deploy and stay the same across redeploys. All projects are allowed by default; set `ENGRAM_CLOUD_ALLOWED_PROJECTS` to a comma separated list on the `engram` service to restrict them.

### Agent contract

- Public URL: `ENGRAM_PUBLIC_URL` (`https://` plus the service's `RAILWAY_PUBLIC_DOMAIN`). The dashboard is at `/dashboard/`.
- Private URL: `http://engram.railway.internal:8080`, exposed as `ENGRAM_PRIVATE_URL`.
- Credentials: `ENGRAM_CLOUD_TOKEN` (the access token) and `ENGRAM_JWT_SECRET` (signing secret, not for clients).
- Auth: send `Authorization: Bearer` followed by the token on every `/sync/*` request. Anonymous requests get `401`. For the dashboard, post the token to `/dashboard/login`.
- Health: `GET /health` returns 200 without credentials.
- API: `POST /sync/mutations/push` and `GET /sync/mutations/pull` for observations, `GET /sync/pull` and `POST /sync/push` for chunks.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17@sha256:3b0cda93be7c8dba2ed484d19393d93845dc3dafb88973e248ba8e6d99d784e1` | Database |
| engram | `ghcr.io/gentleman-programming/engram:3.6.1@sha256:38aefe1d4f7ae4c411d145652ec92e5ba63c796cf06529e8a4f3303cb6e63a95` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `ENGRAM_JWT_SECRET` | engram | (secret) |
| `ENGRAM_CLOUD_TOKEN` | engram | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'export ENGRAM_CLOUD_HOST=0.0.0.0 ENGRAM_PORT=${PORT:-8080} ENGRAM_CLOUD_ALLOWED_PROJECTS=${ENGRAM_CLOUD_ALLOWED_PROJECTS:-*}; exec engram cloud serve'`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/engram-or-just-updated-ai-agent-memory-s)
