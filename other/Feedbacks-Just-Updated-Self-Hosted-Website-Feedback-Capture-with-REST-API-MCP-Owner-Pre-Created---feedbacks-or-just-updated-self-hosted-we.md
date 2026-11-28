# Deploy Feedbacks | (Just Updated) Self-Hosted Website Feedback Capture with REST API & MCP, Owner Pre-Created on Railway

Feedbacks self-hosted feedback capture, REST API, MCP, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/feedbacks-or-just-updated-self-hosted-we)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the owner account is created from generated credentials at first boot, the object-storage bucket is created for you, and the REST API and MCP server take an agent token that the owner mints with one call. Feedbacks is an open-source, self-hosted website feedback tool: a Chrome extension captures screenshots and annotations, and threads, replies, statuses and agent tokens are served over a REST API and a built-in MCP server, on PostgreSQL.

This template runs three services: **feedbacks** (the web app, the REST API at `POST /api/OPERATION` (for example `/api/projects.list`) and the MCP endpoint at `/mcp`, behind one public domain), **postgres** (PostgreSQL 18 on a volume mounted at `/var/lib/postgresql`) and **minio** (an S3-compatible store, `pgsty/silo`, on a volume at `/data`).

**Why there is a storage service.** In production Feedbacks refuses local storage and starts only with a private S3 bucket on an HTTPS endpoint. The minio service gets a public Railway domain only because that gives the endpoint its HTTPS; it is not anonymous. Every request needs the generated `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD`, and the console is switched off. The feedbacks service creates the `feedbacks` bucket on first boot. Point `S3_HOST`, `S3_ACCESS_KEY_ID` and `S3_SECRET_ACCESS_KEY` at AWS S3, R2 or any other HTTPS S3 endpoint to replace it.

**Created at boot.** A stock image has no owner and no way to make one except a CLI, and it needs a unique `ORGANIZATION_ID`. This template's image creates the owner from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, derives a stable `ORGANIZATION_ID` from the database password, builds `DATABASE_URL`, `APP_ORIGIN` and `S3_ENDPOINT` from the variables, trusts two proxy hops so the real client address reaches the login throttle, and then starts the unmodified upstream server. Sign-up is invite-only.

**What persists.** Projects, feedback threads, replies, accounts and agent tokens live in the PostgreSQL volume; screenshots and attachments live in the minio volume.

**Using the web interface.** Open the public URL and sign in with the `ADMIN_EMAIL` and `ADMIN_PASSWORD` values from the feedbacks service variables. The Chrome extension pairs with the same URL.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `feedbacks` service)
- Private URL: `http://feedbacks.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `feedbacks` service
- Auth: `POST /api/auth.login` (JSON `email`, `password`, header `Origin` equal to the public URL) sets a session cookie and returns `csrf`; with the cookie, the header `X-CSRF-Token` and the same `Origin`, `POST /api/tokens.create` returns an agent token shown once, which is then sent as `Authorization: Bearer TOKEN` on every `/api/OPERATION` and `/mcp` call. Without a valid credential the API answers `401`
- Health: `GET /readyz` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:18.6@sha256:74935e72241653ca55e0414067e6d8763aceb8a810eb51b452253ec3dcfc4336` | Database |
| feedbacks | `ghcr.io/bon5co/feedbacks-railway:0.3.3@sha256:517ee99ac51f290c483c611dd38dd59581a2a5563d610b187203868bc0da4e31` | Web service |
| minio | `pgsty/silo:RELEASE.2026-09-16T00-00-00Z` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | postgres | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `POSTGRES_USER` | feedbacks | (secret) |
| `ADMIN_PASSWORD` | feedbacks | (secret) |
| `POSTGRES_PASSWORD` | feedbacks | (secret) |
| `S3_SECRET_ACCESS_KEY` | feedbacks | (secret) |
| `MINIO_ROOT_USER` | minio | (secret) |
| `MINIO_ROOT_PASSWORD` | minio | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/readyz`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'MINIO_BROWSER=off exec silo server /data --address ":${PORT:-8080}"'`
- **Healthcheck:** `/minio/health/live`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/feedbacks-or-just-updated-self-hosted-we)
