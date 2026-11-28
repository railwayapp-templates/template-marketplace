# Deploy Libredesk | (Just Updated) Open Source Helpdesk, Customer Support Desk With Working Invite Links on Railway

Libredesk open source helpdesk, shared inbox customer support desk

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/libredesk-or-just-updated-open-source-he)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the `System` login, the encryption key and the database and Redis passwords are generated, the server cannot start without them, and there is no public registration endpoint, so nobody can claim a fresh instance. Libredesk is an open-source customer support desk (helpdesk): a shared inbox for email, live chat and web forms, with conversation assignment, SLAs, macros, automations and a REST API.

This template runs three services: **libredesk**, the official `libredesk/libredesk` image (v2.9.2) pinned by digest through a thin wrapper, with a volume at `/libredesk/uploads` that holds email attachments and uploaded files; **database**, a PostgreSQL 17 instance with a volume at `/var/lib/postgresql` that holds conversations, contacts and settings; and **cache**, a Redis 8 instance with a volume at `/data`. One public domain serves the agent app and the API. The healthcheck is `GET /health`.

**What the wrapper fixes.** The stock image installs nothing by itself: the schema, the `System` login and upgrades are separate commands, and the public URL (`app.root_url`) is a database setting that stays `http://localhost:9000` until someone signs in and changes it, so every invite link and notification mail points at localhost. The wrapper installs the schema and the `System` login from `LIBREDESK_SYSTEM_USER_PASSWORD`, runs `--upgrade` on each boot, binds the server to Railway's injected `PORT`, and on the first boot writes the Railway domain into `app.root_url` through Libredesk's own settings API, only while it still holds the localhost default, so a custom domain you set later is never overwritten. Measured on a Railway control deploy: the invite and mail base URL is the Railway domain from the first request. The generated password carries a fixed prefix so it always satisfies Libredesk's password rule (upper case, lower case, digit, special character).

**Using it.** Open the domain and sign in with email `System` and the value of `LIBREDESK_SYSTEM_USER_PASSWORD`. Create your own agents under Admin, then add an inbox. Outgoing and incoming email are not configured: add an SMTP/IMAP inbox in the admin area. Everything is stored in PostgreSQL, Redis and the uploads volume, so redeploys keep it. Libredesk is released under AGPL-3.0.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `libredesk` service)
- Private URL: `http://libredesk.railway.internal:8080`
- Credentials: the variable `LIBREDESK_SYSTEM_USER_PASSWORD` on the `libredesk` service (plain text); the login email is `System`
- Auth: `POST /api/v1/auth/login` with JSON `{"email","password"}` sets a session cookie and a `csrf_token` cookie; send the session cookie on every call under `/api/v1/` and, on `POST`/`PUT`/`DELETE`, the `csrf_token` value as an `X-CSRFTOKEN` header. API keys can be minted for an agent in the admin area and sent as `Authorization: token KEY:SECRET`
- Health: `GET /health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| database | `postgres:17-alpine@sha256:526f86d93c6ea08fd3f1fe5605650cacc781b2c6013169a0ad8f42c7d3d84f32` | Database |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| libredesk | `ghcr.io/bon5co/libredesk-railway:2.9.2@sha256:8ecc70b5941a4fa4228227f6a2424cc69690e1dfc2bffc9400e25acb4328a5fe` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |
| `LIBREDESK_DB__USER` | libredesk | (secret) |
| `LIBREDESK_DB__PASSWORD` | libredesk | (secret) |
| `LIBREDESK_REDIS__PASSWORD` | libredesk | (secret) |
| `LIBREDESK_SYSTEM_USER_PASSWORD` | libredesk | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/libredesk/uploads`

**Category:** Other

[View on Railway →](https://railway.com/deploy/libredesk-or-just-updated-open-source-he)
