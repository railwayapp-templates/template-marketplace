# Deploy Colanode Server | (Just Updated) Slack and Notion Alternative, Local-First Workspace, Admin Login Pre-Created on Railway

Colanode server, self-hosted Slack and Notion alternative, local-first

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/colanode-server-or-just-updated-slack-an)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, the database and Redis credentials are generated, the administrator account is created at boot with a password you can sign in with (the stock image has no way to create the first account without an emailed code), and anyone else who registers stays unverified and cannot sign in. Colanode is an open-source, local-first collaboration workspace: chat, pages, databases and files in one place, a self-hosted alternative to Slack and Notion.

This template runs three services: **colanode**, the official `ghcr.io/colanode/server` image (0.4.7) pinned by digest through a thin wrapper, with a volume at `/data` for uploaded files; **database**, a PostgreSQL 17 instance with the pgvector extension and a volume at `/var/lib/postgresql` that holds every account, workspace, message and page; and **cache**, a Redis 8 instance with a volume at `/data` for the job queue, realtime events and upload locks. One public domain serves the Colanode API and sync server. The server listens on its fixed port 3000 and ignores `PORT`, so the domain targets 3000 and the service has no HTTP healthcheck.

**What the wrapper fixes.** The stock image reads a JSON config file and offers no way to create the first account without an emailed one-time code. The wrapper writes that config from plain Railway variables (database and Redis connections, files on the volume, public domain), starts the server, waits for its migrations to finish, and creates one active administrator from `COLANODE_ADMIN_EMAIL` and `COLANODE_ADMIN_PASSWORD`. The administrator is created only when no account with that address exists and the password is stored in the database as an argon2id hash, so a redeploy never overwrites a password you changed. Account verification is set to manual: a stranger who registers is left pending until an administrator verifies the account.

**Using it.** Install the Colanode desktop or mobile app, or open the Colanode web app pointed at your domain, and add the server with `https://YOUR_DOMAIN`. Sign in with the administrator email and password. A personal workspace is created on first login. Email and sign-in with Google are optional and not configured: without SMTP no notification mail is sent. A Colanode client (or an agent calling `/client/v1`) authenticates with the bearer token returned by the login call.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `colanode` service)
- Private URL: `http://colanode.railway.internal:3000`
- Credentials: the variables `COLANODE_ADMIN_EMAIL` and `COLANODE_ADMIN_PASSWORD` on the `colanode` service (plain text)
- Auth: `POST /client/v1/auth/email/login` with JSON `{"email","password"}` returns a `token`; send it as `authorization: Bearer TOKEN` on every later call under `/client/v1`
- Health: `GET /config` returns 200 without credentials and reports the server version

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| colanode | `ghcr.io/bon5co/colanode-railway:0.4.7@sha256:32d68688ad51d0c545b4695ba2bbb54c42ce014be656eeed3357720e1045065f` | Web service |
| database | `pgvector/pgvector:pg17@sha256:b513c48566e4777cd3370451400000c78eda6a08131d68f4c31d4a76f27bd8fd` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | cache | (secret) |
| `DB_USER` | colanode | (secret) |
| `COLANODE_ADMIN_PASSWORD` | colanode | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/colanode-server-or-just-updated-slack-an)
