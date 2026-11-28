# Deploy TryPost | (Just Updated) Social Media Scheduler, Buffer Alternative With Admin Login And API Key Generated on Railway

TryPost self-hosted social media scheduler, post to X, LinkedIn, Instagram

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trypost-or-just-updated-social-media-sch)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, an API key, the application key and the database and Redis passwords are generated, the server cannot start without them, and registration is closed so nobody can sign up on a fresh instance. TryPost is the open-source social media scheduler: plan and publish posts to X, LinkedIn, Instagram, Facebook, TikTok, YouTube and more from one calendar, with a REST API and an MCP endpoint.

This template runs three services: **trypost**, the official `ghcr.io/trypostit/trypost` image (2.1.0) pinned by digest through a thin wrapper, with a volume at `/var/www/html/storage` that holds uploaded media, the Passport signing keys, logs and the generated API key; **database**, a PostgreSQL 16 instance with a volume at `/var/lib/postgresql` that holds workspaces, posts and users; and **cache**, a Redis 8 instance with a volume at `/data` that holds the job queue and cache. One public domain serves the web app, the API and the websocket. The stock image runs nginx, PHP-FPM, Laravel Horizon (the queue workers), the scheduler that publishes due posts and the Reverb websocket server in one container; the wrapper moves nginx onto the injected `PORT` (8080) and forwards the websocket through the same domain. The healthcheck is `GET /up`. A cold first boot runs the database migrations, so allow a few minutes before the first request answers.

**What the wrapper fixes.** The stock image expects you to run an installer, create the first user in the browser and issue an API key by hand, and its websocket client is compiled against `localhost:8080`. The wrapper creates the owner from `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the web server starts, issues an API key for that owner and serves it only behind the admin login, derives a stable `APP_KEY` from a generated secret so sessions and encrypted columns survive redeploys, generates the Passport key pair once on the volume, points the browser's websocket client at your domain over TLS, and retries migrations while the database starts. It refuses to start without a login password of at least 16 characters and database and Redis credentials. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain and sign in as `ADMIN_EMAIL` with `ADMIN_PASSWORD`, then connect your social accounts in the workspace settings. Connecting a network needs that network's developer app: add its client id and secret as variables on the `trypost` service (see the TryPost docs for the variable names per network). Outgoing email is not configured (`MAIL_MAILER=log`): add the `MAIL_*` variables to send invitations and notifications. Everything is stored in PostgreSQL, Redis and the storage volume, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `trypost` service)
- Private URL: `http://trypost.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `trypost` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain). The API key is not a variable: it is served at `/bootstrap/api-key` behind HTTP basic auth with those two values
- Auth: send `Authorization: Bearer $KEY (the key from `/bootstrap/api-key`)` on every call under `/api/`; the web login at `/login` uses `ADMIN_EMAIL` and `ADMIN_PASSWORD`
- Health: `GET /up` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| database | `postgres:16-alpine@sha256:1d5b02d3a9941fbd52437db4107f8c52d6297dac553ca1e5c299ebb3756b4857` | Database |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| trypost | `ghcr.io/bon5co/trypost-railway:2.1.0@sha256:2983ebc02e1ad118250b99cd5a92fed14faa8946ecf31def22d4c719727d2bc9` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |
| `APP_SECRET` | trypost | (secret) |
| `DB_PASSWORD` | trypost | (secret) |
| `DB_USERNAME` | trypost | (secret) |
| `ADMIN_PASSWORD` | trypost | (secret) |
| `REDIS_PASSWORD` | trypost | (secret) |
| `REVERB_APP_SECRET` | trypost | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/trypost-or-just-updated-social-media-sch)
