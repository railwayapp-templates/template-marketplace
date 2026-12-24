# Deploy pgAdmin on Railway

pgAdmin for a Postgres database you already have

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/h1EXJT)

## About

pgAdmin is the most widely used open-source administration and development platform for PostgreSQL. It gives you a web interface for managing databases, running queries, inspecting schemas, monitoring server activity and taking backups, with no local PostgreSQL client to install.

pgAdmin runs as a single Docker container that serves the full management interface. This template deploys the official image with the admin email and password you set at deploy time. A persistent volume at `/var/lib/pgadmin` keeps your saved server connections and settings across redeploys. pgAdmin is most useful deployed in the same project as a Railway PostgreSQL service, so it can reach the database over Railway's private network.

Starting fresh? The [pgAdmin + Postgres](https://railway.com/deploy/pgadmin-postgres?referralCode=alphasec) template deploys pgAdmin with a new database, already connected.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgadmin | `dpage/pgadmin4:9` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 5050 | Port Railway routes traffic and healthchecks to. |
| `PGADMIN_LISTEN_PORT` | 5050 | Port that the server listens on |
| `PGADMIN_DEFAULT_EMAIL` | - | Email address used when setting up the initial administrator account to login to pgAdmin. |
| `PGADMIN_LISTEN_ADDRESS` | 0.0.0.0 | Local address that the servers listens on |
| `PGADMIN_DISABLE_POSTFIX` | True | Whether to use built-in Postfix server or an external mail server. |
| `PGADMIN_DEFAULT_PASSWORD` | (secret) | Password used when setting up the initial administrator account to login to pgAdmin. |

## Configuration

- **Healthcheck:** `/misc/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/pgadmin`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/h1EXJT)
