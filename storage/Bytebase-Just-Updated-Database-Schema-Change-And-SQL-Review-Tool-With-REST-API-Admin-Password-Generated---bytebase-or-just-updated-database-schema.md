# Deploy Bytebase | (Just Updated) Database Schema Change And SQL Review Tool With REST API, Admin Password Generated on Railway

Bytebase database schema change and SQL review with REST API, on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bytebase-or-just-updated-database-schema)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the administrator password and the database password are generated, the administrator account is created at first boot, and the database that holds every project, instance, issue and review survives redeploys. Bytebase is the open-source database DevOps and schema change tool: it reviews SQL, runs approval workflows, rolls schema changes out across PostgreSQL, MySQL, Oracle, SQL Server and other databases, and keeps the history.

This template runs two services on one public domain. **bytebase** is the upstream Bytebase 3.24.1 image pinned by digest. **postgres** is PostgreSQL 17 with a volume at `/var/lib/postgresql`, holding Bytebase's metadata: users, projects, instances, issues, SQL review policies and audit history. Bytebase's embedded database is not used, because upstream documents it as unsuitable for production.

**No default login.** The workspace administrator is `admin@example.com`, created at first boot from the generated `ADMIN_PASSWORD`. The wrapper refuses to start with an empty or short password. First boot also turns off Bytebase's anonymous usage-metrics report.

**One limit, stated plainly.** On the free plan Bytebase cannot turn self-service signup off (it is a paid-plan setting, measured: the settings API refuses it). Anyone who reaches the URL can still register an account. A self-registered account is a workspace member with no project or instance permissions, and it can see the user list. The administrator is created by the wrapper within seconds of the server answering, before a deployer has the URL, so nobody else can claim it first. If open registration is not acceptable, put the domain behind an access proxy or upgrade the plan and switch signup off.

**What the wrapper fixes for Railway.** It builds the metadata database URL from the postgres service's private host and password, waits for the database, listens on Railway's injected `PORT`, and sets the external URL from the generated domain so links, webhooks and the SQL review CI point at the right address.

**Using it.** Sign in at `https://YOUR_DOMAIN/` with `admin@example.com` and `ADMIN_PASSWORD`, add an instance (the database you want to manage), create a project, then submit schema changes as issues. The same works over the API.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `bytebase` service)
- Private URL: `http://bytebase.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `bytebase` service (the password of the fixed user `admin@example.com`, which is not a template variable)
- Auth: `POST /v1/auth/login` with JSON `email` and `password` returns a bearer token valid for one hour; every other `/v1` call sends it as `Authorization: Bearer TOKEN`. A request with no token or a wrong one answers `401`.
- Health: `GET /healthz` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:17.10-alpine@sha256:742f40ea20b9ff2ff31db5458d127452988a2164df9e17441e191f3b72252193` | Database |
| bytebase | `ghcr.io/bon5co/bytebase-railway:3.24.1@sha256:8732dcad5e85be43879181865783eb754e405b3f07f9b877a053ffc40bf07e1f` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `POSTGRES_PASSWORD` | postgres | (secret) |
| `DB_PASSWORD` | bytebase | (secret) |
| `ADMIN_PASSWORD` | bytebase | (secret) |

## Configuration

- **Start command:** `/bin/sh -c 'export POSTGRES_USER=bytebase POSTGRES_DB=bytebase; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/bytebase-or-just-updated-database-schema)
