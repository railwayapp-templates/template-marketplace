# Deploy Baserow | (Just Updated) Open Source Airtable Alternative, Self-Hosted No-Code Database on Railway

Baserow no-code database, open source Airtable alternative; needs 2GB RAM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/baserow-or-just-updated-airtable-alterna)

## About

Baserow is an open source no-code database and a self-hosted Airtable alternative: a spreadsheet-style database with grid, gallery, form, kanban and calendar views, a REST API for every table, webhooks, automations and an application builder. This template deploys Baserow's all-in-one image as three preconfigured services (Baserow, Postgres and Redis) with your admin account already seeded and public sign-up closed.

This template runs Baserow's all-in-one image (backend, Celery workers and the Nuxt web frontend behind Caddy) alongside dedicated Postgres and Redis services. All three carry volumes, so your tables, uploaded files and job state survive every redeploy. The Baserow image follows the Baserow 3 line (the newest major upstream publishes) and is rebuilt weekly, so patch releases arrive on a redeploy and Baserow 4 never arrives unannounced. The database is `postgres:19-alpine` and the cache is `redis:8-alpine`; Baserow 3.0.0's supported-versions table asks for PostgreSQL 14 or newer and Redis 6.2.7 or newer.

The wrapper image seeds your administrator account from `BASEROW_ADMIN_EMAIL` and `BASEROW_ADMIN_PASSWORD` and switches public sign-up off before Caddy binds the public port, and it re-applies the password on every boot, so a redeploy is a working password reset. `BASEROW_PUBLIC_URL` is wired to your Railway domain and `X-Forwarded-Proto` is trusted, so share links, form links and password-reset emails come out as `https://` rather than pointing at localhost.

Give the Baserow service **2 GB of RAM** (measured figures for the 3.0 image are in the Dependencies section). First boot runs the full migration set before the port opens, so expect a few minutes before the URL answers.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `baserow` service)
- Private URL: `http://baserow.railway.internal:8080`
- Credentials: the variables `BASEROW_ADMIN_EMAIL` and `BASEROW_ADMIN_PASSWORD`, set on the `baserow` service
- Auth: `POST /api/user/token-auth/` with that email and password returns a JWT in `token`; send it as `Authorization: JWT TOKEN`. Without it the API answers `401`
- Health: `GET /api/_health/` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| redis | `redis:8-alpine` | Database |
| postgres | `postgres:19-alpine` | Database |
| baserow | `ghcr.io/bon5co/baserow-railway:3` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `REDIS_PASSWORD` | redis | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `SECRET_KEY` | baserow | (secret) |
| `BASEROW_ADMIN_PASSWORD` | baserow | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/baserow/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/baserow-or-just-updated-airtable-alterna)
