# Deploy Outline | (Just Updated) Notion Alternative Team Wiki, Admin Login Pre-Created, No S3 Needed on Railway

Outline team wiki and knowledge base, a Notion alternative, login included

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/outline-or-just-updated-notion-alternati)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, the secrets and the database credentials are generated, a sign-in provider is already wired in, attachments are stored on a volume so no S3 bucket is needed, and nobody else can register. Outline is an open-source team knowledge base and wiki with nested collections, real-time collaboration, Markdown, search and a full API, a self-hosted alternative to Notion and Confluence.

This template runs three services: **outline**, the official `outlinewiki/outline` image (release 1.13.0) pinned by digest through a thin wrapper, with a volume at `/var/lib/outline/data` for uploaded files; **database**, a PostgreSQL 17 instance with a volume at `/var/lib/postgresql`; and **cache**, a Redis instance with a volume at `/data`. One public domain serves Outline on port 8080, with an HTTP healthcheck at `/_health` that turns green only after the database migrations ran and both the app and its sign-in provider answer.

**What the wrapper fixes.** Outline has no password sign-in: it needs an OpenID Connect provider or an e-mailed magic link, so a stock deploy cannot be signed in to until someone configures one, and the most used Railway listing also leaves the S3 settings blank. The wrapper bundles [Dex](https://github.com/dexidp/dex) (release 2.46.1, pinned by digest) as the provider with one static account whose e-mail and password are `ADMIN_EMAIL` and `ADMIN_PASSWORD` (stored as a bcrypt hash computed at boot), runs the database migrations, and opens one public port: `/dex` goes to Dex, everything else to Outline, websockets included. Dex has no registration page, so no stranger can create an account. The first sign-in with the generated login creates the workspace and makes that account its administrator. Redeploys keep the account, the documents and the uploads.

**Using it.** Open your domain, press the sign-in button and enter the administrator e-mail and password. Create an API key under Settings, API, or through the API as below, and an agent can create and read documents with it. E-mail notifications, Slack and other integrations are not configured; set their variables on the `outline` service if you need them.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `outline` service)
- Private URL: `http://outline.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `outline` service (plain text); the Outline API key is created after sign-in
- Auth: `GET /auth/oidc` leads to the Dex form, which takes `login` and `password` and ends in Outline with session cookies; on writes made with the cookie session send the `__Host-csrfToken` cookie value in an `x-csrf-token` header; `POST /api/apiKeys.create` returns a key to send as `Authorization: Bearer KEY` on every `/api` call, which answers 401 without it
- Health: `GET /_health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| outline | `ghcr.io/bon5co/outline-railway:1.13.0@sha256:5604d31c26b4d18a7a17f1e9a47e6e4aa7b5c9bbf8ec7003c572497c76b3dcc0` | Web service |
| database | `postgres:17@sha256:b60e90042aa6b8dbecd58e224b3e36114dbf8ad754465264c2476ad58a86e45c` | Database |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DB_USER` | outline | (secret) |
| `SECRET_KEY` | outline | (secret) |
| `UTILS_SECRET` | outline | (secret) |
| `ADMIN_PASSWORD` | outline | (secret) |
| `DEX_CLIENT_SECRET` | outline | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |

## Configuration

- **Healthcheck:** `/_health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/outline/data`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/outline-or-just-updated-notion-alternati)
