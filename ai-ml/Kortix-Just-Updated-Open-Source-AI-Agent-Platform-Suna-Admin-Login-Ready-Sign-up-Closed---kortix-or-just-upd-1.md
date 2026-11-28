# Deploy Kortix | (Just Updated) Open-Source AI Agent Platform (Suna), Admin Login Ready, Sign-up Closed on Railway

Kortix (Suna) self-hosted AI agent platform, API and web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kortix-or-just-upd-1)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the JWT secret, the database password and the encryption seed are generated, the admin account exists before the site is reachable, and public sign-up is closed. Kortix (formerly Suna) is an open-source platform for running AI agents, with a web UI, an API, per-user accounts and a Supabase-compatible auth and storage layer, a self-hosted alternative to hosted agent platforms.

This template runs eight services, the same eight containers as upstream's self-host stack, each from a thin wrapper image over the pinned upstream image (Kortix 0.16.4): **frontend**, the web UI, public on port 8080 with a healthcheck at `/api/health`; **api**, the Kortix API, public on port 8080 with a healthcheck at `/v1/health`; **kong**, the Supabase-compatible gateway (`/auth/v1`, `/rest/v1`, `/storage/v1`), public on port 8080 with a healthcheck at `/healthz`; **db**, Supabase Postgres with a volume at `/var/lib/postgresql/data`; **auth**, GoTrue; **rest**, PostgREST; **storage**, Supabase Storage with a volume at `/var/lib/storage`; and **gateway**, the private LLM gateway.

**What the wrapper fixes.** Upstream's self-host stack is a compose file with eight containers and a one-time bootstrap script. The wrapper applies what Railway needs: private hosts under `*.railway.internal`, public services on the injected `PORT`, secrets from template variables so they survive redeploys, one admin login created at boot from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, and sign-up closed at two layers (the auth server refuses every new user and the app runs in closed sign-up mode), so a stranger who finds the URL cannot register. Redeploys keep the admin, the accounts and the database.

**Using it.** Open the `frontend` domain and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the `api` service. An agent uses the API: log in against the `kong` domain to get a bearer token, then call the `api` domain with `Authorization: Bearer ACCESS_TOKEN`. The template sets no model-provider key and no managed git provider: add your own model keys in Kortix, and note that creating a workspace through the API answers `503 Managed git provider "github" is not configured` until one is configured.

**License.** Kortix is under the Elastic License 2.0: use it yourself, but do not offer it to third parties as a hosted or managed service, and do not circumvent its license-key functionality.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `api` service); the auth gateway is `https://RAILWAY_SERVICE_KONG_URL` and the web UI is `https://RAILWAY_SERVICE_FRONTEND_URL`
- Private URL: `http://api.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `api` service (plain text), and `JWT_SECRET` on the `kong` service and `api` service (the signing secret of the auth gateway's anon key)
- Auth: sign in with `POST https://RAILWAY_SERVICE_KONG_URL/auth/v1/token?grant_type=password` (header `apikey: ANON_KEY`, JSON body `email` and `password`), then send `Authorization: Bearer ACCESS_TOKEN` to the API; writes answer 401 without it
- Health: `GET /v1/health` on the api domain returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| api | `ghcr.io/bon5co/kortix-railway-api:0.16.4@sha256:41cb687ccabbce4d446fa9b4874b079c704236e4f2150a480c6524d49b3290ba` | Web service |
| gateway | `ghcr.io/bon5co/kortix-railway-gateway:0.16.4@sha256:4a76cd8b24b315530addc19f2ca0abf50572531be159cc3ac04c3fe3cf9ad2f7` | Worker |
| rest | `ghcr.io/bon5co/kortix-railway-rest:0.16.4@sha256:3f012362769438ccbfe0a52d1868af3b2c6bc973b1a8b0ef83b049aa706a6d44` | Worker |
| db | `ghcr.io/bon5co/kortix-railway-db:0.16.4@sha256:871893888aee652c37d78677396c655ed2c3027c91ed9e5b1216af59641f39b4` | Database |
| auth | `ghcr.io/bon5co/kortix-railway-auth:0.16.4@sha256:6d0545d539435f455ee35783f8db0ea34398314259ee97bc0423c70a5ee32714` | Worker |
| frontend | `ghcr.io/bon5co/kortix-railway-frontend:0.16.4@sha256:0a4b3693537b945031fbdbf9bde82d41000f90eeae194dd2adbd1c90a4d1372f` | Web service |
| storage | `ghcr.io/bon5co/kortix-railway-storage:0.16.4@sha256:4f67f09de0d83f863f1c536e743d65aad4a985e32aecca7de3aac647d87c5835` | Database |
| kong | `ghcr.io/bon5co/kortix-railway-kong:0.16.4@sha256:55a6eb118fc51b5ffb96108615d6ae108eae0e9eb002660de6f5092fb115a846` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `JWT_SECRET` | api | (secret) |
| `ADMIN_PASSWORD` | api | (secret) |
| `POSTGRES_PASSWORD` | api | (secret) |
| `KORTIX_SECRET_SEED` | api | (secret) |
| `KORTIX_SECRET_SEED` | gateway | (secret) |
| `PGRST_JWT_SECRET` | rest | (secret) |
| `PGRST_APP_SETTINGS_JWT_SECRET` | rest | (secret) |
| `JWT_SECRET` | db | (secret) |
| `POSTGRES_PASSWORD` | db | (secret) |
| `KORTIX_SECRET_SEED` | db | (secret) |
| `JWT_SECRET` | auth | (secret) |
| `POSTGRES_PASSWORD` | auth | (secret) |
| `KORTIX_SECRET_SEED` | auth | (secret) |
| `JWT_SECRET` | frontend | (secret) |
| `JWT_SECRET` | storage | (secret) |
| `POSTGRES_PASSWORD` | storage | (secret) |
| `KORTIX_SECRET_SEED` | storage | (secret) |
| `JWT_SECRET` | kong | (secret) |
| `POSTGRES_PASSWORD` | kong | (secret) |
| `KORTIX_SECRET_SEED` | kong | (secret) |

## Configuration

- **Healthcheck:** `/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Volume:** `/var/lib/storage`
- **Healthcheck:** `/healthz`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/kortix-or-just-upd-1)
