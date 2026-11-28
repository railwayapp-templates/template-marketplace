# Deploy Superset | (Just Updated) Apache Superset BI Dashboards And SQL Lab With REST API, Admin Password Generated on Railway

Apache Superset data visualization, BI dashboards and SQL Lab on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/superset-or-just-updated-apache-superset)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the administrator password, the secret key and the database password are generated, the administrator account is created at first boot, and the metadata database that holds every dashboard, chart, dataset and saved query survives redeploys. Apache Superset is the open-source business intelligence and data exploration platform: it connects to your SQL databases, builds charts and dashboards, and runs SQL Lab queries.

This template runs two services on one public domain. **superset** is the upstream Apache Superset 6.1.0 image pinned by digest, with the Postgres driver the upstream image does not ship added. **postgres** is PostgreSQL 17 with a volume at `/var/lib/postgresql`, holding Superset's metadata: users, roles, databases, datasets, charts, dashboards and query history. Superset's default SQLite metadata database is not used, because it cannot be shared and does not survive a rebuilt container.

**No default login.** The administrator is the user `admin`, created at first boot from the generated `ADMIN_PASSWORD`; on every later boot the password is set back to the variable, so the variable stays the truth. The wrapper refuses to start with an empty or short password, and refuses to start with an empty or published-default `SUPERSET_SECRET_KEY` (Superset signs sessions and encrypts stored database connection passwords with it, so a generated key is kept stable across redeploys). Open registration is off.

**What the wrapper fixes for Railway.** It builds the metadata database URL from the postgres service's private host and password, waits for the database, runs `superset db upgrade` and `superset init` on every boot, listens on Railway's injected `PORT`, and trusts the edge proxy's forwarded headers so generated links use https.

**Using it.** Sign in at `https://YOUR_DOMAIN/` with `admin` and `ADMIN_PASSWORD`, add a database under Settings, Database Connections (the data you want to analyse, reachable from Railway), create a dataset, then build charts and dashboards or run SQL in SQL Lab. The same works over the API.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `superset` service)
- Private URL: `http://superset.railway.internal:8080`
- Credentials: the variable `ADMIN_PASSWORD` on the `superset` service (the password of the fixed user `admin`, which is not a template variable)
- Auth: `POST /api/v1/security/login` with JSON `username`, `password` and `provider` set to `db` returns an `access_token` valid 15 minutes; every other `/api/v1` call sends it as `Authorization: Bearer TOKEN`. A write also needs a CSRF token: `GET /api/v1/security/csrf_token/` with the bearer token and a cookie jar, then send the result as `X-CSRFToken` with the same cookies and a `Referer` header. A request with no token answers `401`.
- Health: `GET /health` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| superset | `ghcr.io/bon5co/superset-railway:6.1.0@sha256:c4d4fbbf2cacbd7bd179837015101f1224611c3d87d7f6996f9c8abc5e8096fa` | Web service |
| postgres | `postgres:17.10-alpine@sha256:742f40ea20b9ff2ff31db5458d127452988a2164df9e17441e191f3b72252193` | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `DB_PASSWORD` | superset | (secret) |
| `ADMIN_PASSWORD` | superset | (secret) |
| `SUPERSET_SECRET_KEY` | superset | (secret) |
| `POSTGRES_PASSWORD` | postgres | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c 'export POSTGRES_USER=superset POSTGRES_DB=superset; exec docker-entrypoint.sh postgres'`
- **Volume:** `/var/lib/postgresql`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/superset-or-just-updated-apache-superset)
