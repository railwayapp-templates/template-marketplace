# Deploy Discourse | (Just Updated) Forum Software, Community Platform With Admin Login And API Key Generated on Railway

Discourse self-hosted forum, community discussion software, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discourse-or-just-updated-forum-software)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, an admin API key, the application secret and the database and Redis passwords are generated, the server cannot start without them, and the administrator exists with sign-up closed before the first visitor arrives, so nobody can claim the forum through the open setup wizard or register uninvited. Discourse is the open-source forum and community discussion platform: categories and tags, trust levels, moderation tools, chat, plugins and a full admin REST API.

This template runs three services: **discourse**, the official Discourse image (2026.11.0-latest.2) pinned by digest through a thin wrapper, with a volume at `/shared` that holds uploads and backups; **database**, a PostgreSQL 18 instance with the pgvector extension and a volume at `/var/lib/postgresql` that holds topics, posts, users and search indexes; and **cache**, a Redis 8 instance with a volume at `/data` that holds the job queue and message bus. One public domain serves the forum and its API. The stock image runs nginx, the Rails app and the background job worker in one container and listens on port 80, which Railway's healthcheck and edge do not dial; the wrapper moves nginx onto the injected `PORT` (8080), and `GET /srv/status` answers 200 once the app is up. A cold first boot runs the database migrations and compiles assets, so allow several minutes before the first request answers.

**What the wrapper fixes.** The official image has no way to create the first administrator without a person at a terminal or in the setup wizard, and until someone does, sign-up is open to the first visitor. The wrapper creates the administrator from `ADMIN_EMAIL` and `ADMIN_PASSWORD` and an API key from `ADMIN_API_KEY` as soon as the app answers, turns off registration and makes the forum invite-only, and refuses anonymous POSTs to the account-creation routes at the nginx layer, because Discourse itself answers those with HTTP 200 and a decoy "activation mail sent" body meant for bots. Railway mounts volumes owned by root, so the wrapper hands `/shared` to Discourse's user. It refuses to start without a login password of at least 12 characters, a 32-character API key, and database and Redis credentials. The database is pgvector rather than plain Postgres because Discourse's AI plugin migration enables the `vector` extension and fails without it. Checked on a Railway deploy: the API key reads and writes, a write without it answers 403, and an anonymous sign-up answers 403. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain and sign in as `ADMIN_EMAIL` with `ADMIN_PASSWORD` (username `admin`). Outgoing email is not configured: add `DISCOURSE_SMTP_ADDRESS`, `DISCOURSE_SMTP_PORT`, `DISCOURSE_SMTP_USER_NAME` and `DISCOURSE_SMTP_PASSWORD` variables on the `discourse` service to send notifications and invitations. Everything is stored in PostgreSQL, Redis and the `/shared` volume, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `discourse` service)
- Private URL: `http://discourse.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL`, `ADMIN_PASSWORD` and `ADMIN_API_KEY` on the `discourse` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain, the username is `admin`)
- Auth: send the headers `Api-Key: $ADMIN_API_KEY` and `Api-Username: admin` on every API call; the web login uses `ADMIN_EMAIL` and `ADMIN_PASSWORD`
- Health: `GET /srv/status` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| discourse | `ghcr.io/bon5co/discourse-railway:2026.11.0-latest.2@sha256:7d6ac13fdd985c07f2cca9c3295f4ed6157a015ec5a486625ae95c17ac0da95e` | Web service |
| database | `pgvector/pgvector@sha256:78bf48b801e792f99e3ac62b5036fd3876e9be48afda16c1e331af1c75ceb2ff` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | cache | (secret) |
| `ADMIN_API_KEY` | discourse | (secret) |
| `ADMIN_PASSWORD` | discourse | (secret) |
| `DISCOURSE_DB_PASSWORD` | discourse | (secret) |
| `DISCOURSE_DB_USERNAME` | discourse | (secret) |
| `DISCOURSE_REDIS_PASSWORD` | discourse | (secret) |
| `DISCOURSE_SECRET_KEY_BASE` | discourse | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data'`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/shared`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/discourse-or-just-updated-forum-software)
