# Deploy PgBouncer 1.26 with PostgreSQL 18 on Railway

Postgres 18 behind a PgBouncer connection pool, private and ready to use.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgbouncer-126-with-postgresql-18)

## About

PgBouncer is the lightweight, battle-tested connection pooler for PostgreSQL. This template deploys PgBouncer 1.26 in front of a PostgreSQL 18 database on Railway's private network, so many app instances, workers or serverless functions can share a small number of real database connections. Point your apps at one pooled URL and you are done.

Every Postgres connection is a server process that costs memory, and Postgres allows only about 100 by default. Apps with many replicas, background workers or short-lived connections exhaust that quickly. PgBouncer sits between the apps and Postgres, accepts thousands of client connections and hands each transaction a pooled server connection. Hosting it means configuring pools and authentication, keeping it close to the database, and monitoring that it is up. This template generates the PgBouncer configuration from variables, authenticates clients against the real Postgres users (no separate password list), exposes a private health endpoint for Railway, and keeps both services off the public internet.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.7@sha256:0abac5c0e29ac4fb1633aa644b4f3beaef29a05b4dc05f93190b5a7fbb0e7089` | Database |
| PgBouncer | [baranberkay96/pgbouncer-railway](https://github.com/baranberkay96/pgbouncer-railway) (branch: main) (root: /services/pgbouncer) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when the image first starts. |
| `DATABASE_URL` | Postgres | - | Private connection URL for other services in this project. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created when the image first starts. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password (generated). |
| `PORT` | PgBouncer | 8080 | Private healthcheck port (GET /healthz). Not the database port. |
| `AUTH_USER` | PgBouncer | (secret) | Postgres superuser PgBouncer uses to look up client passwords (auth_query) and for the admin console. |
| `DATABASE_URL` | PgBouncer | - | Pooled connection URL for your apps: reference ${{PgBouncer.DATABASE_URL}}. |
| `AUTH_PASSWORD` | PgBouncer | (secret) | Password of AUTH_USER. |
| `POSTGRES_HOST` | PgBouncer | - | Postgres host PgBouncer pools (private network). Point it at another Railway Postgres to pool that one. |
| `POSTGRES_PORT` | PgBouncer | - | Postgres port. |
| `PGBOUNCER_PORT` | PgBouncer | 6432 | Port clients connect to (Postgres protocol). |
| `PGBOUNCER_POOL_MODE` | PgBouncer | transaction | transaction (most apps, prepared statements supported), session (apps that need session state, e.g. LISTEN/NOTIFY, advisory locks) or statement. |
| `PGBOUNCER_CLIENT_TLS` | PgBouncer | allow | TLS for clients: allow (TLS if the client asks, self-signed certificate), require (TLS only, use with a TCP proxy) or disable. |
| `PGBOUNCER_SERVER_TLS` | PgBouncer | disable | TLS from PgBouncer to Postgres (disable on Railway's private network; prefer/require for external hosts). |
| `PGBOUNCER_MIN_POOL_SIZE` | PgBouncer | 0 | Server connections kept open even when idle. |
| `PGBOUNCER_MAX_CLIENT_CONN` | PgBouncer | 1000 | Client connections PgBouncer accepts in total. |
| `PGBOUNCER_DEFAULT_POOL_SIZE` | PgBouncer | 20 | Server connections per database/user pair. |
| `PGBOUNCER_RESERVE_POOL_SIZE` | PgBouncer | 5 | Extra connections allowed when clients wait longer than 3 s. |
| `PGBOUNCER_MAX_DB_CONNECTIONS` | PgBouncer | 80 | Upper limit of server connections per database (keep below Postgres max_connections, 100 by default). 0 = no limit. |
| `PGBOUNCER_QUERY_WAIT_TIMEOUT` | PgBouncer | 120 | Seconds a query may wait for a free server connection before the client gets an error. |
| `PGBOUNCER_SERVER_IDLE_TIMEOUT` | PgBouncer | 600 | Seconds before an idle server connection is closed. |
| `PGBOUNCER_MAX_PREPARED_STATEMENTS` | PgBouncer | 200 | Prepared statements tracked per connection in transaction mode (0 = off). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`

**Category:** Storage · **Tags:** pgbouncer, postgresql, postgres, connection-pooling, database · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/pgbouncer-126-with-postgresql-18)
