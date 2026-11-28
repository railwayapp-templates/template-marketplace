# Deploy PostgREST on Railway

Instant REST API from your Postgres schema with OpenAPI docs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgrest-2)

## About

PostgREST is an open-source web server that turns any PostgreSQL database directly into a RESTful API. It auto-generates endpoints from tables, views, and RPC functions, enforces database roles and Row-Level Security, and serves OpenAPI docs at the root — a complete data API without writing application code.

![PostgREST](https://docs.postgrest.org/en/v16/_images/postgrest.png)

Hosting PostgREST takes one service beside a managed PostgreSQL database. This template wraps the pinned official PostgREST binary with a bootstrap step: on startup it waits for PostgreSQL, creates an idempotent read-only `web_anon` role with `SELECT`-only grants, then execs PostgREST — so the API is usable immediately after deploy with no manual SQL. PostgREST listens on port `3000`, serves its OpenAPI documentation at the root path, and takes all configuration from environment variables. Railway terminates TLS at the edge and injects the database connection string, so the only variables to set are the database references.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| postgrest | [codestorm-official/postgrest](https://github.com/codestorm-official/postgrest) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PGRST_DB_URI` | postgrest | - | Required. Reference to the Railway PostgreSQL service. |
| `PGRST_DB_SCHEMAS` | postgrest | public | Required. Schemas exposed to clients. |
| `PGRST_JWT_SECRET` | postgrest | (secret) | Optional. Enables JWT auth for write access - generate a strong secret first. |
| `PGRST_SERVER_PORT` | postgrest | 3000 | Listen port. Keep at 3000 and set the service port accordingly. |
| `PGRST_DB_ANON_ROLE` | postgrest | web_anon | Required. Anonymous role, created automatically with read-only grants by the entrypoint bootstrap. |
| `PGRST_OPENAPI_SERVER_PROXY_URI` | postgrest | - | Recommended. Makes the OpenAPI docs point at the public domain. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/postgrest-2)
