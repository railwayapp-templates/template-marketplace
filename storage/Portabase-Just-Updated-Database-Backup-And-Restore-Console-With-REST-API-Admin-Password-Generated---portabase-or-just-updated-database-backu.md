# Deploy Portabase | (Just Updated) Database Backup And Restore Console With REST API, Admin Password Generated on Railway

Portabase database backup and restore console with REST API, on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/portabase-or-just-updated-database-backu)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the administrator password, the signing secret and the database password are generated, the administrator account is created at first boot, the REST API is switched on, and your backup console, its database and its local backup storage survive redeploys. Portabase is the open-source web console that schedules, stores and restores backups of PostgreSQL, MySQL, MariaDB, MongoDB and other databases through lightweight agents that run next to the databases.

This template runs two services on one public domain. **portabase** is the upstream Portabase 1.36.2 image pinned by digest (Next.js dashboard, upload server and nginx) with a volume at `/data` for local backup storage and uploads. **postgres** is PostgreSQL 17 with a volume at `/var/lib/postgresql`, holding the console's own data: users, organizations, agents, backup policies and history.

**No default login.** The superadmin is `admin@example.com`, created at first boot from the generated `AUTH_DEFAULT_PASSWORD` (48 characters, generated with a lower-case letter, an upper-case letter, a digit and a special character, which Portabase requires). The wrapper refuses to start with an empty password or signing secret. Anonymous sign-up is off, so nobody else can register.

**What the wrapper fixes for Railway.** Upstream's nginx listens on a fixed port 80, so the wrapper points it at Railway's injected `PORT`. It builds the database URL from the postgres service's private host and password, waits for the database, and sets the public URL and trusted origin from the generated domain so sign-in works behind the Railway edge. It switches on the REST API and its OpenAPI description, and switches off telemetry.

**Using it.** Sign in at `https://YOUR_DOMAIN/` with `admin@example.com` and `AUTH_DEFAULT_PASSWORD`, create an organization, add an agent and run the agent next to each database you want to protect. The agent connects to your public URL and reports its databases, then backups run on the schedule you set and are stored locally on the volume or in an S3 bucket you configure.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `portabase` service)
- Private URL: `http://portabase.railway.internal:8080`
- Credentials: the variable `AUTH_DEFAULT_PASSWORD` on the `portabase` service (the password of the fixed user `admin@example.com`, which is not a template variable)
- Auth: sign in with `POST /api/auth/sign-in/email` (JSON `email` and `password`, with an `Origin` header equal to the public URL) to get a session cookie, then mint an API key with `POST /api/auth/api-key/create` (`configId` `standard`); every `/api/v1` call sends the key in the `x-api-key` header. A request with no key or a wrong key answers `401`.
- Health: `GET /api/health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17.10-alpine@sha256:742f40ea20b9ff2ff31db5458d127452988a2164df9e17441e191f3b72252193` | Database |
| portabase | `ghcr.io/bon5co/portabase-railway:1.36.2@sha256:c289623c7d717019f47970193431139960b9667185f72a55bc599bdc9b2130b8` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `DB_PASSWORD` | portabase | (secret) |
| `PROJECT_SECRET` | portabase | (secret) |
| `AUTH_DEFAULT_PASSWORD` | portabase | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export POSTGRES_USER=portabase POSTGRES_DB=portabase; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/portabase-or-just-updated-database-backu)
