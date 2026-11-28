# Deploy AdventureLog | (Just Updated) Self-Hosted Travel Tracker & Trip Planner, Ready to Use on Railway

AdventureLog self-hosted travel tracker and trip planner, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/adventurelog-or-just-updated-self-hosted)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the database credentials, the Django secret key and the admin password are all generated, and the admin account is created on first boot, so nobody opens a setup page first. AdventureLog is a self-hosted travel tracker and trip planner: log visited places on a world map, plan itineraries into collections, attach photos and notes, and share trips.

This template runs two services from the stock upstream images, pinned by digest: **app** (the AdventureLog all-in-one image: nginx, the SvelteKit web app, the Django REST API and a cache, the only public service) and **db** (PostGIS on a volume at `/var/lib/postgresql`). Uploaded photos and attachments live on a second volume at `/code/media`. On first boot the app runs the migrations, creates the `admin` user from `DJANGO_ADMIN_PASSWORD` and loads the country and region data; that takes a few minutes, so the service has no healthcheck and the public URL answers once the load has finished.

**Browser login works on the generated `up.railway.app` domain.** Upstream sets the session cookie for `.railway.app`, which browsers reject on a Railway subdomain, so a stock deploy bounces you back to the login page. The `app` start command rewrites that cookie domain to your deploy's own host and then hands over to the upstream entrypoint unchanged.

**What persists.** Users, trips, places and API keys live on the `db` volume, photos on the `app` volume. The secret key and the admin password are stable variables, so redeploys keep sessions and stored data valid. Change the admin password in the app after the first login if you want your own.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `app` service)
- Private URL: `http://app.railway.internal:80`
- Credentials: user `admin` (an image default, not a template variable) and the password in the `DJANGO_ADMIN_PASSWORD` variable of the `app` service
- Auth: `POST /auth/app/v1/auth/login` returns a `session_token`; send it as the `sessionid` cookie to `POST /auth/api-keys`, which returns an API key; send that key as an `X-API-Key` header on `/api/` calls. A write without a valid key answers `401`; browser-style `DELETE` calls also need an `Origin` header equal to the public URL
- Health: `GET /health` returns 200

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | `ghcr.io/seanmorley15/adventurelog:v0.13.1@sha256:67ff66e4a2b46b3ca4806a3ecb47cb71c42443ea2d88c18e1ea3dba3ae0d2cf5` | Web service |
| db | `postgis/postgis:16-3.5@sha256:94146ac37bc61e2322f88016056c5920729cb8c64c8542ed590af8fc2abdac07` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `SECRET_KEY` | app | (secret) |
| `POSTGRES_USER` | app | (secret) |
| `POSTGRES_PASSWORD` | app | (secret) |
| `DJANGO_ADMIN_PASSWORD` | app | (secret) |
| `POSTGRES_USER` | db | (secret) |
| `POSTGRES_PASSWORD` | db | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'sed -i "s#proxy_pass http://frontend;#proxy_pass http://frontend; proxy_cookie_domain .railway.app $RAILWAY_PUBLIC_DOMAIN;#" /etc/nginx/nginx.conf && exec /aio/entrypoint.sh supervisord -c /aio/supervisord.conf'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/code/media`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/adventurelog-or-just-updated-self-hosted)
