# Deploy Rybbit | (Just Updated) Open-Source Google Analytics Alternative, Admin Login Generated, Sign-up Closed on Railway

Rybbit open-source web analytics, Google Analytics alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rybbit-or-just-updated-open-source-googl)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin login is generated, sign-up is closed from the first request, and every database lives on a volume. Rybbit is open-source, privacy-friendly web analytics, a self-hosted Google Analytics alternative with pageviews, sessions, funnels, events, web vitals, session replay and a REST API, and no cookie banner to add.

This template runs five services: **web** (the public gateway, the upstream Rybbit client plus nginx), **backend** (the Rybbit API, private), **clickhouse** (events, on a volume at `/var/lib/clickhouse`), **postgres** (accounts, sites and settings, on a volume at `/var/lib/postgresql`) and **redis** (cache and queues, on a volume at `/data`). The Rybbit images are pinned to the v2.9.3 release by digest, and so are the wrappers. One public domain serves the dashboard at `/`, the API at `/api` and the tracking script at `/api/script.js`.

**What the wrappers fix.** Upstream Rybbit makes the first account to sign up the instance admin and has no variable that creates one, so a public deploy hands the whole instance to whoever reaches the sign-up form first. Its client is also built with an empty backend address, so it needs one origin that routes `/api` to the backend and everything else to the client. The backend wrapper waits for Postgres and ClickHouse, runs the migrations, creates the admin from `ADMIN_EMAIL` and `ADMIN_PASSWORD` the first time the database has no user, and then starts the server with `DISABLE_SIGNUP=true`. The web wrapper does the routing and also answers `POST /api/auth/sign-up/email` with 403 at the edge.

Measured on a Railway demo of this template: a sign-up from outside answers 403, the generated admin signs in, a wrong password answers 401, a pageview sent to `/api/track` is stored and queryable, and a real browser signs in at `/login` and lands on the dashboard showing the site and its first session.

**Using it.** Open the domain, go to `/login` and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the `backend` service variables. Create a site, then add the tracking script to your pages as a `script` tag with `src` set to `https://RAILWAY_PUBLIC_DOMAIN/api/script.js`, the attribute `data-site-id` set to the site id and the attribute `defer`. An agent can do the same through the API below. Redeploys keep the same login, because the admin is only created when the database has no user, and the data is on the volumes.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `web` service)
- Private URL: `http://backend.railway.internal:3001` (the API, private) and `http://web.railway.internal:8080` (the gateway)
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `backend` service are the admin login, given as plain text
- Auth: `POST /api/auth/sign-in/email` with a JSON body `{"email":"...","password":"..."}` and an `Origin` header equal to the public URL returns a session cookie; send the cookie on every call. Without it a read or write answers 401. Sign-up is closed (`POST /api/auth/sign-up/email` answers 403). Event ingest, `POST /api/track`, and `GET /api/script.js` are public by design, because a tracked page sends them.
- Health: `GET /api/health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| clickhouse | `ghcr.io/bon5co/rybbit-railway-clickhouse:latest@sha256:95e846c8e50c54b3da8e863ecbe59dae538b828e6e0e83196b3959675d22354e` | Database |
| backend | `ghcr.io/bon5co/rybbit-railway-backend:latest@sha256:7cdd98282739229f5c8cfe7650bd0720c2f0a57a7c02496517e760e900d7d55b` | Worker |
| web | `ghcr.io/bon5co/rybbit-railway:latest@sha256:f80e344eed144e88e7e3660ae8587b6718270459d1e3ea3bd0ee6d8a97a08507` | Web service |
| redis | `redis:8.6.4-alpine` | Database |
| postgres | `postgres:17.10-alpine` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `CLICKHOUSE_PASSWORD` | clickhouse | (secret) |
| `ADMIN_PASSWORD` | backend | (secret) |
| `REDIS_PASSWORD` | backend | (secret) |
| `POSTGRES_PASSWORD` | backend | (secret) |
| `BETTER_AUTH_SECRET` | backend | (secret) |
| `CLICKHOUSE_PASSWORD` | backend | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'rm -rf /data/lost+found && chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --maxmemory-policy noeviction --dir /data'`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/rybbit-or-just-updated-open-source-googl)
