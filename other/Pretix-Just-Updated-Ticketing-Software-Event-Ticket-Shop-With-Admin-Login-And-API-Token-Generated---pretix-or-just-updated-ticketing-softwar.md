# Deploy Pretix | (Just Updated) Ticketing Software, Event Ticket Shop With Admin Login And API Token Generated on Railway

Pretix self-hosted ticketing, event ticket shop software, Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pretix-or-just-updated-ticketing-softwar)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, an organizer API token and the database and Redis passwords are generated, the server cannot start without them, and the upstream default login (`admin@localhost` with password `admin`) is replaced before the web server starts, so nobody can walk into a fresh shop with a published password. Pretix is the open-source ticketing and event shop: ticket sales, seat and quota management, vouchers, check-in, payment plugins and a full REST API.

This template runs three services: **pretix**, the official `pretix/standalone` image (2026.9.2) pinned by digest through a thin wrapper, with a volume at `/data` that holds media, the generated secret key and logs; **database**, a PostgreSQL 16 instance with a volume at `/var/lib/postgresql` that holds events, orders and users; and **cache**, a Redis 8 instance with a volume at `/data` that holds sessions, the cache and the background job queue. One public domain serves the shop, the backend and the API. The stock image runs nginx, gunicorn and a celery worker in one container and listens on port 80, which Railway's edge does not dial; the wrapper moves nginx onto the injected `PORT` (8080). Pretix answers 400 to any Host header that is not its configured URL, which includes Railway's healthcheck host, so the template publishes with no HTTP healthcheck; `GET /healthcheck/` answers 200 once the app is up. A cold first boot runs the database migrations, so allow a few minutes before the first request answers.

**What the wrapper fixes.** The official image creates `admin@localhost` with the password `admin` on first migration, and its sign-up page is open to anyone who finds the URL. The wrapper replaces that login with `ADMIN_EMAIL` and `ADMIN_PASSWORD` before the web server starts, creates an organizer (`main`) with an administrators team and an API token from `ADMIN_API_KEY`, and switches public registration off. It hands `/data` to Pretix's service user because Railway mounts volumes owned by root, retries migrations while the database starts, and refuses to start without a login password of at least 12 characters, a 32-character API key and database and Redis credentials. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain, go to `/control/` and sign in as `ADMIN_EMAIL` with `ADMIN_PASSWORD`. Outgoing email is not configured: add `PRETIX_MAIL_HOST`, `PRETIX_MAIL_PORT`, `PRETIX_MAIL_USER`, `PRETIX_MAIL_PASSWORD` and `PRETIX_MAIL_FROM` variables on the `pretix` service to send order confirmations and tickets. Everything is stored in PostgreSQL, Redis and the `/data` volume, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `pretix` service)
- Private URL: `http://pretix.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL`, `ADMIN_PASSWORD` and `ADMIN_API_KEY` on the `pretix` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain, the organizer is `main`)
- Auth: send the header `Authorization: Token $ADMIN_API_KEY` on every API call under `/api/v1/`; the backend login at `/control/` uses `ADMIN_EMAIL` and `ADMIN_PASSWORD`
- Health: `GET /healthcheck/` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pretix | `ghcr.io/bon5co/pretix-railway:2026.9.2@sha256:7e91900e2fd350fe3f5238701bf824e371a811905439f66b051b04f8a8b276ec` | Web service |
| database | `postgres:16-alpine@sha256:1d5b02d3a9941fbd52437db4107f8c52d6297dac553ca1e5c299ebb3756b4857` | Database |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `ADMIN_API_KEY` | pretix | (secret) |
| `ADMIN_PASSWORD` | pretix | (secret) |
| `PRETIX_DATABASE_USER` | pretix | (secret) |
| `PRETIX_DATABASE_PASSWORD` | pretix | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data'`

**Category:** Other

[View on Railway →](https://railway.com/deploy/pretix-or-just-updated-ticketing-softwar)
