# Deploy Kaneo | (Just Updated) Self-Hosted Project Management with REST API & MCP, Admin Pre-Created on Railway

Kaneo self-hosted project management, REST API, MCP, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kaneo-or-just-updated-self-hosted-projec)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the instance administrator is created from generated credentials at first boot, public sign-up is closed before the first request is served, and the REST API takes a bearer token from a normal sign-in. Kaneo is an open-source, self-hosted project management tool: workspaces, projects, kanban boards, tasks, labels, time tracking, notifications, API keys and a built-in MCP server, on PostgreSQL.

This template runs two services: **kaneo** (the web app and the REST API behind one public domain) and **postgres** (PostgreSQL 18 on a volume mounted at `/var/lib/postgresql`). The kaneo service keeps no state of its own; every workspace, project and task lives in the database.

**Locked from boot.** A stock Kaneo lets the first visitor to the URL register and become the instance administrator, regenerates its session signing secret (`AUTH_SECRET`) on every start when unset (every session dies on each redeploy), and its bundled nginx listens on a hard-coded port that Railway's proxy and healthcheck never reach. This template's image listens on Railway's `PORT`, refuses to start without a stable `AUTH_SECRET`, creates the administrator from `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the sign-up route is reachable (it answers 503 until then) and then turns public registration off in the instance settings.

**What persists.** Users, workspaces, projects, tasks, comments and API keys live in the PostgreSQL volume. File attachments need an S3-compatible bucket (`S3_*` variables, see the Kaneo docs); without one, attachments are unavailable and everything else works.

**Using the web interface.** Open the public URL and sign in with the `ADMIN_EMAIL` and `ADMIN_PASSWORD` values from the kaneo service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `kaneo` service)
- Private URL: `http://kaneo.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `kaneo` service
- Auth: sign in with `POST /api/auth/sign-in/email` (JSON `email`, `password`); the response header `set-auth-token` is a token to send as `Authorization: Bearer TOKEN` on every `/api` request, and without it the API answers `401`. After sign-in an agent can also create an API key (`x-api-key` header) from the web interface
- Health: `GET /api/health` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:18.6@sha256:74935e72241653ca55e0414067e6d8763aceb8a810eb51b452253ec3dcfc4336` | Database |
| kaneo | `ghcr.io/bon5co/kaneo-railway:2.49.0@sha256:b6bf1b6bc3f3b039239c481e8cc86e12c321d1a9f8dd99df6cbb776baab6cb1f` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `AUTH_SECRET` | kaneo | (secret) |
| `POSTGRES_USER` | kaneo | (secret) |
| `ADMIN_PASSWORD` | kaneo | (secret) |
| `POSTGRES_PASSWORD` | kaneo | (secret) |
| `NOTIFICATION_SECRET_ENCRYPTION_KEY` | kaneo | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/kaneo-or-just-updated-self-hosted-projec)
