# Deploy Whatomate | (Just Updated) WhatsApp Business Platform, Shared Inbox, Chatbot and Campaigns, Admin Login Pre-Created on Railway

Whatomate WhatsApp Business platform, shared inbox, chatbot and campaigns

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whatomate-or-just-updated-whatsapp-busin)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, the JWT secret, the encryption key and the database and Redis credentials are generated, and the administrator is created at boot, so the stock `admin@admin.com` / `admin` login of the upstream image does not exist. Whatomate is an open-source WhatsApp Business platform: a shared team inbox, chatbot flows, bulk campaigns, message templates, contact management and a REST API on top of the WhatsApp Cloud API.

This template runs three services: **whatomate**, the official `shridh0r/whatomate` image (0.1.1-beta-0.17) pinned by digest through a thin wrapper, with a volume at `/app/uploads` for media; **database**, a PostgreSQL 17 instance with a volume at `/var/lib/postgresql` that holds contacts, chats, flows and settings; and **cache**, a Redis 8 instance with a volume at `/data`. One public domain serves the dashboard, the API and the WhatsApp webhook (`/api/webhook`). The healthcheck is `GET /health`.

**What the wrapper fixes.** The upstream image ships no configuration file, refuses to start in production without a 32-character JWT secret and an allowed-origins list, and creates a default administrator of `admin@admin.com` with the password `admin`, which anyone on a public domain can sign in with. The wrapper builds every `WHATOMATE_SECTION__KEY` style setting from plain Railway variables, binds the server to Railway's injected `PORT`, allows the Railway domain as the origin, and creates the administrator from `WHATOMATE_ADMIN_EMAIL` and `WHATOMATE_ADMIN_PASSWORD`. The default administrator is created only while no user exists, so a redeploy never touches existing data. Registration needs the UUID of an organization, which only an invitation link carries, so a stranger cannot create an account. Measured on a Railway control deploy: the stock login is refused and the generated login works.

**Using it.** Open the domain and sign in with `WHATOMATE_ADMIN_EMAIL` and `WHATOMATE_ADMIN_PASSWORD`. To send and receive messages, add a WhatsApp Business account under Settings: Meta gives you an access token and a phone number ID, and you point Meta's webhook at `https://YOUR_DOMAIN/api/webhook`. Whatomate is released under AGPL-3.0.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `whatomate` service)
- Private URL: `http://whatomate.railway.internal:8080`
- Credentials: the variables `WHATOMATE_ADMIN_EMAIL` and `WHATOMATE_ADMIN_PASSWORD` on the `whatomate` service (plain text)
- Auth: `POST /api/auth/login` with JSON `{"email","password"}` sets auth cookies; send the cookie jar on every call under `/api/`, and on writes echo the `whm_csrf` cookie value in an `X-CSRF-Token` header. Whatomate also issues per-user API keys for programmatic access
- Health: `GET /health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| database | `postgres:17-alpine@sha256:526f86d93c6ea08fd3f1fe5605650cacc781b2c6013169a0ad8f42c7d3d84f32` | Database |
| whatomate | `ghcr.io/bon5co/whatomate-railway:0.1.1-beta-0.17@sha256:c64cdaa9f5e4947acb3acbbde35dabfb3bd936dc5169eec122d469c4fb93261a` | Web service |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `DB_USER` | whatomate | (secret) |
| `JWT_SECRET` | whatomate | (secret) |
| `WHATOMATE_ADMIN_PASSWORD` | whatomate | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/uploads`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/whatomate-or-just-updated-whatsapp-busin)
