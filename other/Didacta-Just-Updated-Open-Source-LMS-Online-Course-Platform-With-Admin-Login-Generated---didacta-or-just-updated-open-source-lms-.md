# Deploy Didacta | (Just Updated) Open Source LMS, Online Course Platform With Admin Login Generated on Railway

Didacta open source LMS, online course platform, admin login and REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/didacta-or-just-updated-open-source-lms-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, the auth secret, the setup token and the database and Redis passwords are generated, the server cannot start without them, and public sign-up is closed so nobody can register on a fresh instance. Didacta Community is an open-source learning management system (LMS): build courses and learning paths, enrol learners, issue certificates and extend it with modules, with a REST API and Swagger docs.

This template runs three services: **didacta**, the official `ghcr.io/va360labs/didacta-community` image (0.1.0-beta.26) pinned by digest through a thin wrapper, with a volume at `/app/data` that holds uploaded files and the generated keys; **database**, a PostgreSQL 16 instance with the pgvector extension and a volume at `/var/lib/postgresql` that holds courses, users and progress; and **cache**, a Redis 8 instance with a volume at `/data` that holds queues and cache. One public domain serves the web app and the API. The image runs the Next.js web app and the NestJS API in one container; the wrapper moves the web app onto the injected `PORT` (8080) and the API stays on an internal port. The healthcheck is `GET /healthz`. A cold first boot applies 44 database migrations, so allow a few minutes before the first request answers.

**What the wrapper fixes.** The stock image expects you to open a setup page and create the first organisation and administrator by hand. The wrapper creates both from `ADMIN_EMAIL` and `ADMIN_PASSWORD` through Didacta's own setup endpoint (guarded by the generated `DIDACTA_SETUP_TOKEN`) as soon as the API answers, sets the public host the application checks requests against, and repairs one Railway-specific failure: a deploy killed while the first migration is running leaves a half-applied baseline that makes every later start fail, so the wrapper resets the empty database schema and applies the migrations again, and leaves any database that holds finished migrations alone. Not reproduced on a Railway control of an incumbent listing.

**Using it.** Open the domain and sign in as `ADMIN_EMAIL` with `ADMIN_PASSWORD`; you are the super administrator of the organisation `didacta`. Add learners from the admin area, because public registration is disabled. Outgoing email is not configured: add the `SMTP_*` variables to send invitations and notifications. Didacta is released under the Didacta Sustainable Use License: internal use is free, managed hosting and resale need a commercial agreement with the vendor. Everything is stored in PostgreSQL, Redis and the data volume, so redeploys keep it.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `didacta` service)
- Private URL: `http://didacta.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `didacta` service (plain text; `ADMIN_EMAIL` is `admin@` plus the public domain)
- Auth: `POST /api/v1/auth/signin` with JSON `{"email","password"}` returns `tokens.accessToken`; send it as `Authorization: Bearer ACCESS_TOKEN` on every call under `/api/v1/`. Interactive API docs are at `/api/docs`
- Health: `GET /healthz` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| database | `pgvector/pgvector:pg16@sha256:484e838076e04939d27d3e176e91c86eea96236126023be8d3059761122e579f` | Database |
| cache | `redis:8.2.1-alpine@sha256:987c376c727652f99625c7d205a1cba3cb2c53b92b0b62aade2bd48ee1593232` | Database |
| didacta | `ghcr.io/bon5co/didacta-railway:0.1.0-beta.26@sha256:ae2738ef735cdfc468ad1f242790a967c8111c5a58830387b28000f01db32d92` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `REDIS_PASSWORD` | cache | (secret) |
| `AUTH_SECRET` | didacta | (secret) |
| `ADMIN_PASSWORD` | didacta | (secret) |
| `DIDACTA_SETUP_TOKEN` | didacta | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/didacta-or-just-updated-open-source-lms-)
