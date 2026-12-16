# Deploy Rust on Railway

Rust 1.100.1 [Dec '26] | Axum + Postgres (API, SQLx, Healthcheck)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rust-1)

## About

One-click deploy of a production Rust service: Axum API on PostgreSQL 19,
healthcheck configured, migrations embedded, zero variables to fill in.
Rust 1.100.1, stated and live tested.

You deploy two services. The **app** service builds from this repo's
Dockerfile: cargo-chef caches the dependency layer, your crate compiles
in release mode, and a stripped binary ships in a slim non-root runtime
image. It binds `[::]:$PORT`, answers `GET /health` with a live database
check, logs JSON, and drains in-flight requests on SIGTERM. The
**Postgres** service is PostgreSQL 19 on a persistent volume, private to
the project. `DATABASE_URL` is wired between them, so there is nothing
to configure at deploy time. On boot the app connects with retry, runs
embedded SQLx migrations, and starts serving.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| app | [ninja-templates/rust-axum-postgres-starter-railway](https://github.com/ninja-templates/rust-axum-postgres-starter-railway) | Web service |
| Postgres | `postgres:19.0@sha256:4ea94de574c17f0372722806c949757050fbb1cd7648410fe45d6bba275cc00e` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | app | 8080 | Port the app binds; Railway routes public traffic here |
| `RUST_LOG` | app | info | tracing log filter, for example info,sqlx=warn |
| `DATABASE_URL` | app | - | PostgreSQL connection string, wired to the Postgres service |
| `POSTGRES_DB` | Postgres | postgres | Database created on first init |
| `DATABASE_URL` | Postgres | - | Connection string for other services on the private network |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser created on first init |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql`

**Category:** Starters · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/rust-1)
