# Deploy BlogFactory | (Just Updated) AI Blog Content Engine with MCP, Postgres, Data Survives Redeploys on Railway

BlogFactory AI blog content engine with MCP, Postgres and S3 storage

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/blogfactory-or-just-updated-ai-blog-cont)

## About

**Built for an LLM agent to deploy and use.** There is no setup form and nothing to fill in: every secret is generated at deploy time, the admin account is created by the first sign-up with a generated address, and the contract below lists the addresses, variable names and one script that signs up, creates an MCP token and calls the 22-tool MCP endpoint.

BlogFactory is an open-source AI blog content engine. You connect a site, give it an OpenRouter key, and it researches, drafts and queues articles for that site's voice and sitemap. Agents and editors work with it through a web app, a REST API and a Model Context Protocol (MCP) server at `/mcp` that can read content and write drafts but cannot read credentials, publish live or delete content.

This template runs five services, all pinned by digest to BlogFactory 0.1.0. `web` is an nginx server with the web app and the only public service; it forwards `/api` and `/mcp` to the API over Railway's private network, so the browser talks to one address. `api` is the Bun and Hono API server; on every start it creates the storage bucket, applies the database migrations and then serves. `postgres` is PostgreSQL 17 on a volume. `minio` is an S3-compatible object store (the community `pgsty/minio` build, AGPL-3.0) on a volume, holding article images and uploads. `scheduler` runs the API's drain job every six hours, which publishes queued articles and generates scheduled content.

Sign-up is open on a fresh instance, but a new account is only approved if its address is listed in `ADMIN_EMAILS`. The template generates that address (`admin-` plus 12 random hex characters, then `@blogfactory.invalid`), so a stranger who finds the URL cannot claim the admin account; read it from the `api` service variables, sign up with it, and the account is created as an approved admin. Other sign-ups wait for approval. To generate articles you add your own OpenRouter key in the app under Control, Article Settings, Keys. To use your own admin address, change `ADMIN_EMAILS` on `api` and redeploy.

BlogFactory is released under the GNU AGPL-3.0. Running it for yourself or your organisation is fine; if you offer a modified version to others over a network you must publish your changes. The [wrapper images](https://github.com/bon5co/blogfactory-railway) only bake in configuration and a start script.

### Agent contract

- Public URL: `WEB_APP_URL` on the `api` service (`https://` plus the `web` service's public domain).
- Private URL: `http://api.railway.internal:8080` (API, MCP) and `http://web.railway.internal:8080` (web).
- Credentials: `ADMIN_EMAILS` (the admin address) on `api`. You choose the password at sign-up. `JWT_SECRET`, `API_KEY_ENCRYPTION_SECRET`, `CRON_SECRET`, `POSTGRES_PASSWORD`, `MINIO_ROOT_PASSWORD` are generated per deploy and stay server-side.
- Auth: `POST /api/auth/signup` with `{"email", "password", "consent": true}` returns `{"token"}`; `POST /api/auth/login` returns one for an existing account. Send it as `Authorization: Bearer TOKEN` on `/api/*`. For MCP, `POST /api/mcp/tokens` with `{"name", "scopes": ["content:read", "drafts:write"], "site_ids": [...]}` returns `{"secret": "bf_mcp_..."}`; send it as `Authorization: Bearer SECRET` to `/mcp`.
- Health: `GET /api/health` returns 200 (liveness) and `GET /api/ready` returns 200 only when Postgres and the storage bucket are reachable, both on the public URL; unauthenticated `GET /mcp` returns 401.

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| scheduler | `ghcr.io/bon5co/blogfactory-api:0.1.0@sha256:711358cf7287f4343a75d46dc4a82d83f935b03db216f3606d528dc67b594bd2` | Worker |
| postgres | `postgres:17.10-alpine` | Database |
| minio | `pgsty/minio@sha256:b6bfe7239bfc83fb90d31612d9704d86039dd714f7904b3f1ad68f211e602372` | Database |
| web | `ghcr.io/bon5co/blogfactory-web:0.1.0@sha256:634673da1e1ed2519c198787bceae91181dd3da540195f3f2aed99a533ca7e7e` | Web service |
| api | `ghcr.io/bon5co/blogfactory-api:0.1.0@sha256:711358cf7287f4343a75d46dc4a82d83f935b03db216f3606d528dc67b594bd2` | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `CRON_SECRET` | scheduler | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `MINIO_ROOT_USER` | minio | (secret) |
| `MINIO_ROOT_PASSWORD` | minio | (secret) |
| `JWT_SECRET` | api | (secret) |
| `CRON_SECRET` | api | (secret) |
| `S3_SECRET_ACCESS_KEY` | api | (secret) |
| `API_KEY_ENCRYPTION_SECRET` | api | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'sleep 120; while true; do bun run src/run-cron-once.ts || true; sleep 21600; done'`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'exec /usr/bin/minio server /data --address :9000 --console-address :9001'`
- **Volume:** `/data`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/ready`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/blogfactory-or-just-updated-ai-blog-cont)
