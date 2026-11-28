# Deploy Rustrak | (Just Updated) Self-Hosted Sentry Alternative, Error Tracking API Token Ready From Boot on Railway

Rustrak self-hosted Sentry-compatible error tracking, REST API, SQLite

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rustrak-or-just-updated-self-hosted-sent)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the API token and the session secret are generated, the dashboard login exists from the first request, and the REST API takes the generated token as a Bearer header. Rustrak is a self-hosted, Sentry-compatible error tracker: point any Sentry SDK at its DSN and read the grouped issues in the dashboard or over the API.

This template runs one service, **rustrak** (a single Rust process serving the API, the ingest endpoint and the dashboard, with a built-in SQLite database), with the database on one volume mounted at `/data`. There is no separate database or queue service to run.

**Ready from boot.** A stock Rustrak needs a human to sign in to the dashboard and mint an API token before any API call works, builds the DSN from the bind address (`0.0.0.0:8080`) and sends anonymous telemetry. This template's image creates the admin account (`admin@example.com`, add an `ADMIN_EMAIL` variable to change it) from `ADMIN_PASSWORD`, installs `API_TOKEN` as a real API token, derives `PUBLIC_URL` from the Railway domain so DSNs point at your public URL, turns telemetry off, and refuses to start if a secret is empty.

**What persists.** Projects, issues, events, accounts and tokens live on the volume at `/data`.

**Using the web interface.** Open the public URL and sign in as `admin@example.com` with the `ADMIN_PASSWORD` value from the service variables.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `rustrak` service)
- Private URL: `http://rustrak.railway.internal:8080`
- Credentials: the variable `API_TOKEN` on the `rustrak` service for the API; `ADMIN_PASSWORD` (login `admin@example.com`; add an `ADMIN_EMAIL` variable to change it) for the dashboard
- Auth: send the header `Authorization: Bearer API_TOKEN_VALUE` (the value of the `API_TOKEN` variable) on every `/api` management request; without a valid token the API answers `401`. SDKs send events with the project DSN, whose public key authenticates `POST /api/PROJECT_ID/envelope/`
- Health: `GET /health` returns 200 without credentials

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rustrak | `ghcr.io/bon5co/rustrak-railway:0.25.0@sha256:a2905811a0920b804d775d84144183a1c9ff03083610481c9565cfaace21e68c` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_TOKEN` | (secret) |
| `ADMIN_PASSWORD` | (secret) |
| `SESSION_SECRET_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/rustrak-or-just-updated-self-hosted-sent)
