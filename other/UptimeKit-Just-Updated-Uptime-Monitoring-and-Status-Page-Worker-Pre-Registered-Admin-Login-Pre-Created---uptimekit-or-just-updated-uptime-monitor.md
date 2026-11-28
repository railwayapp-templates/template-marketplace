# Deploy UptimeKit | (Just Updated) Uptime Monitoring and Status Page, Worker Pre-Registered, Admin Login Pre-Created on Railway

UptimeKit uptime monitoring and status page, self-hosted, with a worker

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/uptimekit-or-just-updated-uptime-monitor)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the administrator login, the database credentials and the worker key are generated, the administrator account is created at boot with a password you can sign in with, a worker that runs the checks is already registered and connected, and public sign-up is closed from the first request. UptimeKit is an open-source uptime monitoring platform: HTTP, keyword, JSON, TCP, ping and DNS monitors, incidents and public status pages, a self-hosted alternative to UptimeRobot and Better Stack.

This template runs three services: **uptimekit**, the official `ghcr.io/uptimekit/dash` image (release 5.2.2) pinned by digest through a thin wrapper, which serves the dashboard, the API and the status pages; **worker**, the official `ghcr.io/uptimekit/worker` image (5.2.2) pinned by digest, which runs the monitor checks and reports to the dashboard over Railway's private network; and **database**, a PostgreSQL 18 instance with the TimescaleDB extension and a volume at `/var/lib/postgresql` that holds every account, monitor, incident and check result. One public domain serves UptimeKit; the dashboard answers on port 8080 with an HTTP healthcheck at `/api/health` that turns green only after the administrator and the worker exist.

**What the wrapper fixes.** The stock image lets the first visitor create the instance administrator, and ships no worker: monitors run only after someone creates a worker in the admin panel and copies its one-time key into a second service. The wrapper starts the app on a loopback port, creates the administrator from `ADMIN_EMAIL` and `ADMIN_PASSWORD`, registers a worker whose key is `WORKER_API_KEY` (stored as a SHA-256 hash, as the app stores keys it generates), and only then opens the public port. Nothing outside the container can reach a sign-up form while the instance has no administrator, and every later sign-up is refused (the proxy reports it as 403). A redeploy keeps the administrator and rewrites only the worker key hash, so rotating `WORKER_API_KEY` on both services rotates the key.

**Using it.** Open your domain and sign in with the administrator email and password, then add monitors in the dashboard or through the API below. The worker is registered in the location `us`. Email, Slack and other notification channels, and the optional Apprise sidecar, are not configured.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `uptimekit` service)
- Private URL: `http://uptimekit.railway.internal:8080`
- Credentials: the variables `ADMIN_EMAIL` and `ADMIN_PASSWORD` on the `uptimekit` service (plain text); `WORKER_API_KEY` on the `uptimekit` and `worker` services is the worker's key
- Auth: `POST /api/auth/sign-in/email` with JSON `{"email","password"}` and an `origin` header equal to the public URL sets a session cookie; send the cookie on every `/api/rpc/...` call, which answers 401 without it
- Health: `GET /api/health` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| database | `timescale/timescaledb:2.27.1-pg18@sha256:639a43b70247489e618da0351ac7c9ffb139790dc672cd42c50cec60b2a33497` | Database |
| uptimekit | `ghcr.io/bon5co/uptimekit-railway:5.2.2@sha256:a4a53daf6654decb6b8b928cf084d7b08a434f42ae7404c3dc5a5fd158b64487` | Web service |
| worker | `ghcr.io/uptimekit/worker@sha256:2b0d61f0cff86505a0467b04f139de269dcac9fcd70cc2c2c82cb51d7d223769` | Worker |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |
| `DB_USER` | uptimekit | (secret) |
| `APP_SECRET` | uptimekit | (secret) |
| `ADMIN_PASSWORD` | uptimekit | (secret) |
| `WORKER_API_KEY` | uptimekit | (secret) |
| `WORKER_API_KEY` | worker | (secret) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/uptimekit-or-just-updated-uptime-monitor)
