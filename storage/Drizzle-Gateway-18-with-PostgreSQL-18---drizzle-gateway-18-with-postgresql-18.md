# Deploy Drizzle Gateway 1.8 with PostgreSQL 18 on Railway

Self-hosted Drizzle Studio behind a master password, plus Postgres 18.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/drizzle-gateway-18-with-postgresql-18)

## About

Drizzle Gateway is the Drizzle Team's self-hosted server for Drizzle Studio, the database browser of the Drizzle ORM ecosystem. This template deploys Drizzle Gateway 1.8 behind a generated master password, next to a PostgreSQL 18 database on Railway's private network, so you can browse and edit data in Drizzle Studio from your own infrastructure.

Drizzle Gateway is a single Bun process that serves the Drizzle Studio web app and connects to your databases (PostgreSQL, MySQL, MariaDB, SQLite/Turso/D1 and ClickHouse) from the server side. It stores saved connections and sessions in a small file store that must sit on a persistent volume. The gateway only asks for a login when a master password is set; without one, anyone with the URL gets full access. This template always sets one (generated), refuses to start open if the password is missing or too short, keeps the store on a volume, pins the image by digest, and bundles a private Postgres the gateway can reach as `postgres.railway.internal`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Drizzle Gateway | [baranberkay96/drizzle-gateway-railway](https://github.com/baranberkay96/drizzle-gateway-railway) (branch: main) (root: /services/gateway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.7@sha256:0abac5c0e29ac4fb1633aa644b4f3beaef29a05b4dc05f93190b5a7fbb0e7089` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Drizzle Gateway | 4983 | Port the gateway listens on (public domain and healthcheck). |
| `MASTERPASS` | Drizzle Gateway | - | Master password, 8-128 characters (generated). Full admin access; without it the gateway would be open, so the template never starts without one. |
| `STORE_PATH` | Drizzle Gateway | /app | Where the gateway keeps saved connections and sessions (the volume). |
| `DATABASE_URL` | Drizzle Gateway | - | Bundled Postgres URL. In the gateway, add a PostgreSQL connection and pick this variable from the environment list. |
| `SESSION_TTL_DAYS` | Drizzle Gateway | 30 | Days a login session stays valid. |
| `POSTGRES_DB` | Postgres | railway | Default database created when the image first starts. |
| `DATABASE_URL` | Postgres | - | Private connection URL for other services in this project. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created when the image first starts. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password (generated). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage · **Tags:** drizzle, drizzle-studio, drizzle-gateway, postgresql, database · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/drizzle-gateway-18-with-postgresql-18)
