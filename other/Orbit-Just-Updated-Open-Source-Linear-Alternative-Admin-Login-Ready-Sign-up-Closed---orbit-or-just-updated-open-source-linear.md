# Deploy Orbit | (Just Updated) Open-Source Linear Alternative, Admin Login Ready, Sign-up Closed on Railway

Orbit self-hosted Linear alternative: task manager, issues, sprints

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/orbit-or-just-updated-open-source-linear)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the auth secret, the database and Redis passwords and the storage key are generated, the admin account and the first workspace exist before the site is reachable, and public sign-up is closed. Orbit is an open-source, realtime, keyboard-first task manager with issues, boards, sprints, projects and docs, a self-hosted alternative to Linear and Jira with no per-seat price.

This template runs seven services, the same seven containers as upstream's compose stack, each from a thin wrapper image over the pinned upstream image (Orbit 2026.09.24): **gateway**, a Caddy edge that serves the app, public on port 8080 with a healthcheck at `/healthz`; **storage**, a SeaweedFS S3 endpoint, public on port 8080 with a healthcheck at `/healthz` and a volume at `/data`; **db**, Postgres with a volume at `/var/lib/postgresql`; **redis**, with a volume at `/data`; **web**, the Orbit app; **realtime**, the WebSocket server; and **scheduler**, the job runner.

**What the wrapper fixes.** Upstream's self-host stack is a compose file with seven containers and manual first-run steps. The wrapper applies what Railway needs: private hosts under `*.railway.internal`, a public edge on the injected `PORT`, secrets from template variables so they survive redeploys, services that wait for their database before they start, the storage bucket created at boot, one admin login and a first workspace created at boot from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, and sign-up closed to every address outside the admin's generated domain. Redeploys keep the admin, the accounts and the data.

**Using it.** Open the `gateway` domain and sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the `web` service. An agent signs in against `/api/auth/sign-in/email` and keeps the session cookie for the API calls below. Orbit's own status for self-hosting is **Preview**: it fits evaluation and small teams, and upstream does not yet call it a supported production release. Email sending and Slack are off; the template sets no mail provider.

**License.** Orbit is under the Apache License 2.0.

### Agent contract

- Public URL: `https://RAILWAY_SERVICE_GATEWAY_URL` (the `gateway` domain, also the `BETTER_AUTH_URL` variable of the `web` service); the S3 endpoint for uploads is the `storage` domain
- Private URL: `http://web.railway.internal:3001`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `web` service (plain text)
- Auth: sign in with `POST /api/auth/sign-in/email` (JSON body `email` and `password`, header `Origin` set to the public URL) and send the returned session cookie; writes answer 401 without it
- Health: `GET /api/health` on the gateway domain returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gateway | `ghcr.io/bon5co/orbit-railway-gateway:2026.09.24@sha256:2075d697ec671d896381a16252a125eaf20956654591bb0a1529beaa6350ae36` | Web service |
| db | `ghcr.io/bon5co/orbit-railway-db:2026.09.24@sha256:0ac4a633c533a804acfb9b052bdf299672fc7258f5839fee208c7705457ebc4a` | Database |
| storage | `ghcr.io/bon5co/orbit-railway-storage:2026.09.24@sha256:7f90b316ef4e6871585eddad6493de43494709d4dcdb88db11bae66d2797defd` | Web service |
| web | `ghcr.io/bon5co/orbit-railway-web:2026.09.24@sha256:bbc116341991ecf7da7b95acfcd4f909570ded5f950ef1cc3d3b58b6437cffa4` | Worker |
| realtime | `ghcr.io/bon5co/orbit-railway-realtime:2026.09.24@sha256:b378088cfb7306dd86a90b1b27dde6aa244b1bed1478d020399827c54ad9bd3b` | Worker |
| redis | `ghcr.io/bon5co/orbit-railway-redis:2026.09.24@sha256:55506e7c52a89e4ab6e1630189eaddb9e93452850d9af28562123b8062126f0b` | Database |
| scheduler | `ghcr.io/bon5co/orbit-railway-scheduler:2026.09.24@sha256:dee1aeb825458b35dc762684f4282f25a8ff73d3a4838e558a8c78e235cdab8a` | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `CRON_SECRET` | gateway | (secret) |
| `REDIS_PASSWORD` | gateway | (secret) |
| `POSTGRES_PASSWORD` | gateway | (secret) |
| `BETTER_AUTH_SECRET` | gateway | (secret) |
| `S3_SECRET_ACCESS_KEY` | gateway | (secret) |
| `POSTGRES_PASSWORD` | db | (secret) |
| `S3_SECRET_ACCESS_KEY` | storage | (secret) |
| `CRON_SECRET` | web | (secret) |
| `ADMIN_PASSWORD` | web | (secret) |
| `REDIS_PASSWORD` | web | (secret) |
| `POSTGRES_PASSWORD` | web | (secret) |
| `BETTER_AUTH_SECRET` | web | (secret) |
| `S3_SECRET_ACCESS_KEY` | web | (secret) |
| `CRON_SECRET` | realtime | (secret) |
| `REDIS_PASSWORD` | realtime | (secret) |
| `POSTGRES_PASSWORD` | realtime | (secret) |
| `BETTER_AUTH_SECRET` | realtime | (secret) |
| `S3_SECRET_ACCESS_KEY` | realtime | (secret) |
| `REDIS_PASSWORD` | redis | (secret) |
| `CRON_SECRET` | scheduler | (secret) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/orbit-or-just-updated-open-source-linear)
