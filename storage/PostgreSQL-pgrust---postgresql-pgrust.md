# Deploy PostgreSQL pgrust on Railway

PostgreSQL on pgrust, the Rust rewrite of Postgres. SSL on by default.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgresql-pgrust)

## About

pgrust is an experimental rewrite of PostgreSQL in Rust. It speaks the Postgres wire protocol and passes the Postgres 18 regression suite, so apps, drivers, ORMs and psql connect to it exactly as they would to Postgres.

This template runs the postgres-pgrust image: pgrust with SSL on by default plus Railway's Postgres variables and server defaults. Railway recognises it as a Postgres database, so you get the Database tab: browse and edit tables, run SQL, view Stats and Query Statistics, regenerate the password and install extensions. Data lives on a volume, the service stays private until you add public access, and certificates renew automatically. pgrust is not production ready yet, so keep data you cannot lose on stock Postgres.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgrust | `ghcr.io/claretnnamocha/postgres-pgrust:18` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `POSTGRES_DB` | railway | Database created on first boot. |
| `DATABASE_URL` | - | Private connection string. Use it from other services as ${{pgrust.DATABASE_URL}}. |
| `LOG_TO_STDOUT` | true | Send the server log to stdout so routine lines are not shown as errors. |
| `POSTGRES_USER` | (secret) | Superuser created on first boot. |
| `POSTGRES_PASSWORD` | (secret) | Superuser password, generated on deploy. Change it with Database > Config > Regenerate. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/postgresql-pgrust)
