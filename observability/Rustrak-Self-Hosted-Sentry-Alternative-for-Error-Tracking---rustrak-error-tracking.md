# Deploy Rustrak — Self-Hosted Sentry Alternative for Error Tracking on Railway

Sentry-compatible error tracking, logs and traces in one small container.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rustrak-error-tracking)

## About

![Rustrak self-hosted error tracking dashboard showing the issues list with event counts and trends](https://raw.githubusercontent.com/rustrak/rustrak/main/apps/dashboard/public/screenshots/wide.png)

Deploy Rustrak on Railway and get Sentry-compatible error tracking without the Sentry bill. Rustrak is a Rust server with **1,800+ GitHub stars**, released under AGPL-3.0, that accepts events from the official Sentry SDKs: change the DSN and your app reports to your own server. Sentry's Team plan starts at about $26/month and charges for volume; this template runs for a few dollars a month with no event quotas.

---

Self-hosting Sentry itself is a large job: the official self-hosted bundle runs dozens of containers and asks for 16 GB of RAM. Most small teams give up and accept per-event pricing instead. Rustrak exists for exactly that gap: the same SDK protocol in one small binary.

Railway handles the rest. The template wires Rustrak to Postgres over the private network, issues an HTTPS domain, generates the session key, the database password and the first admin password, and restarts the service if it stops. Ingestion is two-phase: the server writes each envelope to disk, returns `200` to your SDK and processes it in the background, so a burst of errors never slows down your app.

**Sign in and change the default admin straight away.** The first admin is created as `admin@example.com` with the generated `RUSTRAK_ADMIN_PASSWORD`. Change the email and password in the dashboard on day one, because anyone who guesses the email and finds the password could read your error data. This template pins Rustrak v0.30.1; newer releases exist, and you can move to them by changing the image tag.

Typical cost: **about $5 to $10/month** on Railway for Rustrak plus Postgres. Sentry's Team plan starts at about $26/month and bills extra once you pass its included events.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17-alpine` | Database |
| rustrak | `ghcr.io/onepush-dev/rustrak:v0.30.1-postgres` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated password of the postgres superuser; shared with rustrak through DATABASE_URL |
| `PUBLIC_URL` | rustrak | - | Public HTTPS address written into every DSN and alert link; follows the Railway domain |
| `DATABASE_URL` | rustrak | - | Postgres connection string built from the postgres service's private domain and password |
| `CREATE_SUPERUSER` | rustrak | - | Creates the first admin on first boot (email:password) from RUSTRAK_ADMIN_PASSWORD; ignored once any user exists |
| `SESSION_SECRET_KEY` | rustrak | (secret) | Generated 64-character key that signs and encrypts login sessions; keep it stable (changing it logs everyone out) |
| `RUSTRAK_ADMIN_PASSWORD` | rustrak | (secret) | Generated password of the first admin (admin@example.com); read it here, then change it in the dashboard |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/rustrak-error-tracking)
