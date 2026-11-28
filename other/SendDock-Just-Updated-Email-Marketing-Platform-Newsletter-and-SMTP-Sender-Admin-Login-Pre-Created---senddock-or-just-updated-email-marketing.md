# Deploy SendDock | (Just Updated) Email Marketing Platform, Newsletter and SMTP Sender, Admin Login Pre-Created on Railway

SendDock email marketing platform, self-hosted newsletter and SMTP sender

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/senddock-or-just-updated-email-marketing)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, the JWT secret and the database and Redis credentials are generated, and the administrator is created at boot, so nobody can claim a fresh instance through the first-run setup page. SendDock is an open-source email marketing and transactional email platform: subscribers, segments, templates, campaigns, broadcasts, webhooks and a REST API that sends through your own SMTP server.

This template runs three services: **senddock**, the official `ghcr.io/senddock/senddock` image (0.8.3) pinned by digest through a thin wrapper; **database**, a PostgreSQL 17 instance with a volume at `/var/lib/postgresql` that holds subscribers, campaigns, templates and settings; and **cache**, a Redis 8 instance with a volume at `/data`. The app keeps nothing on its own disk. One public domain serves the dashboard and the API. The healthcheck is `GET /health`.

**What the wrapper fixes.** SendDock's first-run setup endpoint (`POST /api/v1/setup`) creates the first administrator for whoever calls it first, so a stock deploy on a public domain can be claimed by a stranger before you open the page. It also needs `DATABASE_URL` and `REDIS_URL` assembled by hand. The wrapper builds both from the Railway variables, binds the server to Railway's injected `PORT`, and as soon as `/health` answers it creates the administrator from `SENDDOCK_ADMIN_EMAIL` and `SENDDOCK_ADMIN_PASSWORD` and stores the Railway domain as the public URL (used in unsubscribe and tracking links). It acts only while `setup_required` is true, so a redeploy never touches existing data. Measured on a Railway control deploy: setup is closed (`public signup: 403`) and the generated login works. The generated password carries a fixed prefix so it always satisfies SendDock's password rule (upper case, digit, special character).

**Using it.** Open the domain and sign in with `SENDDOCK_ADMIN_EMAIL` and `SENDDOCK_ADMIN_PASSWORD`. Outgoing mail is not configured: add your SMTP server under the project's SMTP settings in the dashboard before sending. Pro features need a licence key entered in the dashboard and are not required. SendDock is released under AGPL-3.0.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `senddock` service)
- Private URL: `http://senddock.railway.internal:8080`
- Credentials: the variables `SENDDOCK_ADMIN_EMAIL` and `SENDDOCK_ADMIN_PASSWORD` on the `senddock` service (plain text)
- Auth: `POST /api/v1/auth/login` with JSON `{"email","password"}` sets an `access_token` cookie (and a refresh cookie); send the cookie on every call under `/api/v1/`. Project API keys can be minted under `/api/v1/projects/{id}/keys` for sending mail
- Health: `GET /health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| senddock | `ghcr.io/bon5co/senddock-railway:0.8.3@sha256:56818cd1da190445028c1b754cabd45648d6c82b66f7f1b75565624f6405fd3f` | Web service |
| database | `postgres:17-alpine@sha256:526f86d93c6ea08fd3f1fe5605650cacc781b2c6013169a0ad8f42c7d3d84f32` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | cache | (secret) |
| `DB_USER` | senddock | (secret) |
| `JWT_SECRET` | senddock | (secret) |
| `SENDDOCK_ADMIN_PASSWORD` | senddock | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/senddock-or-just-updated-email-marketing)
