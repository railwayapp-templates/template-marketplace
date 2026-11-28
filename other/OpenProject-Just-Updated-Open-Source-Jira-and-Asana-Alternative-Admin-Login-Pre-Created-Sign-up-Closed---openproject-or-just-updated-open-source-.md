# Deploy OpenProject | (Just Updated) Open-Source Jira and Asana Alternative, Admin Login Pre-Created, Sign-up Closed on Railway

OpenProject project management software, Jira and Asana alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openproject-or-just-updated-open-source-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has no fields to fill: the admin password, the API token, the secret key and the database password are generated, the admin account exists before the site is reachable, and self-registration is closed. OpenProject is open-source project management software with work packages, Gantt charts, boards, time tracking, wikis, meetings and team planners, a self-hosted alternative to Jira, Asana and Monday.

This template runs two services: **openproject**, the official OpenProject 17.9.8 slim image pinned by digest in a thin wrapper, which owns the one public domain on port 8080 with an HTTP healthcheck at `/health_checks/default` and a volume at `/var/openproject/assets` for attachments and caches; and **database**, PostgreSQL 17 with a volume at `/var/lib/postgresql`.

**What the wrapper fixes.** Stock OpenProject needs four containers from one image (web, worker, cron, one-shot seeder) sharing an assets volume, which Railway cannot attach to more than one service, and it leaves self-registration open with the admin password set to `admin` and a forced change on first login. The wrapper runs the migrations and seeder, creates the `admin` account with the generated `ADMIN_PASSWORD`, turns self-registration off, creates an admin API token from `API_TOKEN`, and runs the web server and the background worker side by side in one container. Redeploys keep the admin, the projects and every attachment.

**Using it.** Open your domain and sign in as `admin` with `ADMIN_PASSWORD`. An agent uses the API instead: send HTTP basic auth with the user name `apikey` and `API_TOKEN` as the password to `/api/v3`. E-mail delivery, the real-time collaborative editing server and the document converters are off; the first start migrates the database and takes about two minutes.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `openproject` service)
- Private URL: `http://openproject.railway.internal:8080`
- Credentials: the variables `ADMIN_PASSWORD` (web login, user name `admin`) and `API_TOKEN` (API) on the `openproject` service (plain text); `ADMIN_EMAIL` is the admin e-mail address
- Auth: the API takes HTTP basic auth with the user name `apikey` and `API_TOKEN` as the password (`curl -u "apikey:$API_TOKEN"`); API routes answer 401 without it
- Health: `GET /health_checks/default` returns 200 without credentials

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openproject | `ghcr.io/bon5co/openproject-railway:17.9.8@sha256:e848d41572dba09ab8c5b617f63a4acacfa2b6e4e477e5c11182208a2c834465` | Web service |
| database | `postgres:17@sha256:b60e90042aa6b8dbecd58e224b3e36114dbf8ad754465264c2476ad58a86e45c` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `API_TOKEN` | openproject | (secret) |
| `ADMIN_PASSWORD` | openproject | (secret) |
| `SECRET_KEY_BASE` | openproject | (secret) |
| `POSTGRES_USER` | database | (secret) |
| `POSTGRES_PASSWORD` | database | (secret) |

## Configuration

- **Healthcheck:** `/health_checks/default`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/openproject/assets`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/openproject-or-just-updated-open-source-)
