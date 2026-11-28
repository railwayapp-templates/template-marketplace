# Deploy Frappe LMS | (Just Updated) Open-Source LMS, Online Courses, API Key Preset on Railway

Frappe LMS open-source learning platform: courses, quizzes, REST API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/frappe-lms-or-just-updated-open-source-l)

## About

Frappe LMS (the Learning app, built on the Frappe framework) is an open-source learning management system: courses with chapters and lessons, video and text content, quizzes with scoring, assignments, programming exercises, batches and cohorts, certificates, discussions, and a student and instructor dashboard. Every document type is exposed over a REST API. It is the open-source alternative to Teachable and Thinkific.

This template deploys Frappe LMS (frappe 16, lms 16.4.0, payments 16.0.1) as **two** services, the application and MariaDB. The deploy form has nothing you have to fill in, and the `Administrator` account already has an API key and secret.

Frappe LMS is not one process. A working install needs the web server, a background worker for queued jobs (emails, certificates, scheduled reports), a scheduler, a socket.io service for realtime updates, redis for the cache and the job queues, and nginx in front to serve the built frontend and route the websocket. `frappe_docker` splits those across six containers around a shared `sites/` volume.

A Railway volume attaches to exactly one service, and frappe's web, worker and scheduler all read and write the same `sites/` directory. So on Railway, Frappe LMS is a single container by necessity: this template runs the full process set under `honcho`, exactly as `bench start` does, and if any one process exits the container is restarted rather than left half-running. Redis runs inside that container, which is why you pay for two services and not four.

What this template does differently from a stock Frappe LMS deploy:

- **The app is actually in the image.** The upstream `ghcr.io/frappe/lms` image is broken: every tag from `v2.52.1` to `v2.69.1` and from `v16.0.0` to `v16.4.0` contains only the `frappe` framework, with no `lms` and no `payments` app, although the upstream build workflow is green (checked tag by tag on 2026-11-24). This template's image installs `payments` v16.0.1 and `lms` v16.4.0 from their release tags and builds the frontend, so `/lms` serves the learning UI.
- **The API key pair is preset.** `Administrator` gets `FRAPPE_API_KEY` and `FRAPPE_API_SECRET` from the service variables on every boot, so a script or an AI agent can call the REST API with a token header and never opens the login page.
- **Public sign-up is closed.** Nobody can register an account from the internet; you create users from the admin desk.
- **Custom domains work.** nginx passes the fixed site name `learn` as `X-Frappe-Site-Name`, so frappe resolves the same site whatever `Host` arrives.

Sizing: measured about 400 MB for the application container at idle and 180 MB for MariaDB, so the Hobby plan is enough to start.

**First boot creates the site before anything listens on a port**: `bench new-site --install-app payments --install-app lms` took about a minute on a 5-core machine and under two minutes on Railway. The template sets no healthcheck, because Railway's 300 second default would race a slow first boot. Every later boot finds the existing site and starts in seconds.

### Agent contract

- Public URL: `https://$RAILWAY_PUBLIC_DOMAIN` (the `frappe-lms` service's generated domain); the learning UI is at `/lms`
- Private URL: `http://frappe-lms.railway.internal:8080`
- Credentials: API key in the variable `FRAPPE_API_KEY`, API secret in `FRAPPE_API_SECRET`; browser login is `Administrator` with the secret in `ADMIN_PASSWORD`
- Auth: send the header `Authorization: token FRAPPE_API_KEY:FRAPPE_API_SECRET` on every API call; a request without it answers 403, a wrong key answers 401
- Health: `GET /api/method/ping` returns 200 `{"message":"pong"}` without authentication

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| mariadb | `ghcr.io/bon5co/erpnext-railway-mariadb:latest` | Database |
| frappe-lms | `ghcr.io/bon5co/frappe-lms-railway:latest` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `MARIADB_ROOT_PASSWORD` | mariadb | (secret) |
| `ADMIN_PASSWORD` | frappe-lms | (secret) |
| `FRAPPE_API_KEY` | frappe-lms | (secret) |
| `DB_ROOT_PASSWORD` | frappe-lms | (secret) |
| `FRAPPE_API_SECRET` | frappe-lms | (secret) |

## Configuration

- **Volume:** `/var/lib/mysql`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/frappe/frappe-bench/sites`

**Category:** Other

[View on Railway →](https://railway.com/deploy/frappe-lms-or-just-updated-open-source-l)
