# Deploy Umami | (Just Updated) Self-Hosted Analytics, Google Analytics Alternative on Railway

Self-hosted Umami web analytics with Postgres and Redis, no cookies

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/umami-v320-or-google-analytics-alternati)

## About

**Built for an LLM agent to deploy and use.** Umami is open-source, self-hosted web analytics and a Google Analytics alternative: pageviews, events, sessions, funnels and UTM breakdowns for as many sites as you like, from a tracking script of about 2 KB, with no cookies and the data in your own PostgreSQL database. This template deploys Umami 3 with PostgreSQL 19 and Redis 8. The deploy form has no fields to fill: the admin password, the app secret and the hash salt are generated, and the admin account is claimed before the web server opens its port.

The template runs three services: **umami**, a thin wrapper around the official `umamisoftware/umami` image on its major line (`ghcr.io/bon5co/umami-railway:3`, rebuilt weekly); **postgres**, the official `postgres` image on major line 19 with a volume at `/var/lib/postgresql` that holds every site, event and user; and **redis**, the official `redis` image on major line 8 with a volume at `/data`, passworded and persisted, because Umami 3 reads it on the tracking hot path for website, user and team lookups and for auth tokens. One public domain serves the dashboard, the API and the tracking script.

**What the wrapper fixes.** Every stock Umami deployment creates its admin user inside database migration `01_init` with a hardcoded bcrypt hash of the password `umami` and a fixed user id, and upstream offers no environment variable to change it. The documented flow is to log in and change the password, which on a public Railway domain is a race with the whole internet. The wrapper sets the admin credentials from `UMAMI_ADMIN_PASSWORD` after the migrations run and before the HTTP server binds its port, and refuses to start when that variable is empty. The first request the public URL serves is against a claimed instance, and the password can be rotated by editing the variable and redeploying. The image rolls inside Umami major line 3 and never crosses to a new major version; Umami applies its database migrations on boot.

**Using it.** Open the public URL, sign in as `admin` with the value of `UMAMI_ADMIN_PASSWORD` from the umami service variables, add a website, and paste the tracking script into the site. An agent signs in through the API and creates websites with the bearer token.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `umami` service)
- Private URL: `http://umami.railway.internal:8080`
- Credentials: the variable `UMAMI_ADMIN_PASSWORD` on the `umami` service (the login of user `admin`; add a `UMAMI_ADMIN_USERNAME` variable to change the user name)
- Auth: `POST /api/auth/login` with a JSON body of `username` and `password` returns a `token`; send it as `Authorization: Bearer TOKEN` on every other call under `/api/`
- Health: `GET /api/heartbeat` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| umami | `ghcr.io/bon5co/umami-railway:3` | Web service |
| redis | `redis:8` | Database |
| postgres | `postgres:19-trixie` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `APP_SECRET` | umami | (secret) |
| `UMAMI_ADMIN_PASSWORD` | umami | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/api/heartbeat`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'chown -R redis:redis /data && exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --appendonly yes --dir /data'`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'export POSTGRES_DB=umami; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/umami-v320-or-google-analytics-alternati)
