# Deploy Hi.Events | (Just Updated) Open Source Eventbrite Alternative, Ticketing with Postgres, Admin Pre-Set on Railway

Hi.Events event ticketing software: sell tickets, manage events, self-host

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hievents-or-just-updated-open-source-eve)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields. Hi.Events, the open-source event ticketing and management platform (an Eventbrite alternative), comes up with a Postgres database, an administrator account already created from a generated password, public registration closed, and a public HTTPS address. The contract below lists every address, variable name and one script that logs in and creates an organizer through the API.

Hi.Events here is the official `daveearley/hi.events-all-in-one` image, version 2.2.0 (Laravel API, Node frontend, nginx), behind a thin wrapper pinned by digest.

This template runs two services: Hi.Events (wrapper image) and Postgres 17. On every boot the wrapper binds nginx to Railway's port, derives the public address from the service domain, derives the application key from `APP_KEY_SEED`, waits for Postgres, runs the migrations, and creates the administrator `admin@example.com` with the password `ADMIN_PASSWORD` if no user exists yet. Redeploys keep the data: Postgres has a volume at `/var/lib/postgresql` and uploaded images live on a volume at `/app/backend/storage/app`, which is write-tested at boot. Sign-up of new accounts is closed (`APP_DISABLE_REGISTRATION=true`); the administrator invites others from the dashboard. Background jobs run inline (sync queue) and mail goes to the service log until you set `MAIL_*` variables. Stripe payments are off until you add your own `STRIPE_*` keys.

### Agent contract

- Public URL: `https://` plus the `RAILWAY_PUBLIC_DOMAIN` value of the `hi-events` service (dashboard at `/`, API at `/api`)
- Private URL: `http://hi-events.railway.internal:8080`
- Credentials: `ADMIN_PASSWORD` (password of the administrator, generated, 32 characters; the login email is the fixed `admin@example.com`); `JWT_SECRET`, `APP_KEY_SEED` and `DATABASE_URL` are internal and need not be handled
- Auth: `POST /api/auth/login` with JSON `email` and `password` returns a `token`; send it as `Authorization: Bearer TOKEN` on every other API call
- Health: `GET /api/` returns 200 without authentication; `GET /api/users/me` without a token returns 401 and `POST /api/organizers` without a token returns 401 (write without key: 401)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `pgvector/pgvector:pg17@sha256:7d0a41464797aeb9862dfdc0bbf1526b82cfd324cdd8036df19e3545f4a9ccb8` | Database |
| hi-events | `ghcr.io/bon5co/hi-events-railway:latest@sha256:13fd5b945b43e0c0dc4ac57bed249fe88ada58018abea29dd35cc1db2481a0c4` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `JWT_SECRET` | hi-events | (secret) |
| `ADMIN_PASSWORD` | hi-events | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/backend/storage/app`

**Category:** Other

[View on Railway →](https://railway.com/deploy/hievents-or-just-updated-open-source-eve)
