# Deploy AFFiNE | (Just Updated) Notion and Miro Alternative, Admin Login Pre-Created, Sign-up Closed on Railway

AFFiNE Notion and Miro alternative, docs, whiteboards and databases

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/affine-or-just-updated-notion-and-miro-a)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login and the database and Redis credentials are generated, the administrator is created at boot, and public sign-up is closed, so the first visitor to the domain cannot take the workspace over. AFFiNE is an open-source, privacy-first workspace that combines docs, whiteboards and databases in one place, an alternative to Notion and Miro.

This template runs three services: **affine**, the official `ghcr.io/toeverything/affine` image (0.27.4) pinned by digest through a thin wrapper, with a volume at `/root/.affine` for the server's signing key and uploaded blobs; **database**, a PostgreSQL 16 instance with the pgvector extension and a volume at `/var/lib/postgresql` that holds every document, user and setting; and **cache**, a Redis 8 instance with a volume at `/data` for queues and sessions. One public domain serves the web app and the API. The healthcheck is `GET /info`.

**What the wrapper fixes.** The stock image expects its database and Redis settings as environment variables, needs a one-shot predeploy step (signing key and database migrations) before the server starts, lets the first visitor to the setup page become the administrator, and allows anyone to register. The wrapper builds the settings from plain Railway variables, binds the server to Railway's injected `PORT`, runs the predeploy step, creates the administrator from `AFFINE_ADMIN_EMAIL` and `AFFINE_ADMIN_PASSWORD`, and turns sign-up off. Once the administrator exists the first-run endpoint refuses further calls, and a sign-in for an unknown address answers `SIGN_UP_FORBIDDEN`. The administrator is created only while no user exists, so a redeploy never touches existing data.

**Using it.** Open the domain and sign in with `AFFINE_ADMIN_EMAIL` and `AFFINE_ADMIN_PASSWORD`. Add more users from the admin panel; they cannot register themselves. Run it on a plan with at least 1 GB of memory: the server idles at about 375 MB.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `affine` service)
- Private URL: `http://affine.railway.internal:8080`
- Credentials: the variables `AFFINE_ADMIN_EMAIL` and `AFFINE_ADMIN_PASSWORD` on the `affine` service (plain text)
- Auth: `POST /api/auth/sign-in` with JSON `{"email","password"}` sets session cookies; send the cookie jar on every call to `/graphql`, the API that the web app itself uses
- Health: `GET /info` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| database | `pgvector/pgvector:pg16@sha256:484e838076e04939d27d3e176e91c86eea96236126023be8d3059761122e579f` | Database |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| affine | `ghcr.io/bon5co/affine-railway:0.27.4@sha256:a3ce6787839da224dda7a47fb3d184347988fe04c525bed0d162e59a30de2172` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |
| `DB_USER` | affine | (secret) |
| `AFFINE_ADMIN_PASSWORD` | affine | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/info`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/.affine`

**Category:** Other

[View on Railway →](https://railway.com/deploy/affine-or-just-updated-notion-and-miro-a)
