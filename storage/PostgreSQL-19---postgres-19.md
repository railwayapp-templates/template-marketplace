# Deploy PostgreSQL 19 on Railway

Enjoy the new PostgreSQL generation: 19, live on Railway in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgres-19)

## About

PostgreSQL 19 is the latest major release of the world's most-loved relational database. This template runs the official Docker image with a persistent volume, private networking, and a generated password — the newest Postgres on Railway, deployable in one click. Data survives redeploys on its volume, and password authentication is on by default.

Hosting PostgreSQL 19 takes one service and one volume. The official image initializes the database on first boot from the service variables, with data checksums on for corruption detection. It is reachable two ways: privately from the same project over the private network, and from outside through Railway's TCP proxy. The volume at `/var/lib/postgresql` keeps data across redeploys; the image starts as root only to fix ownership, then runs as the unprivileged `postgres` user. This is the first PostgreSQL 19 template in the marketplace; point-in-time recovery arrives with Railway's PostgreSQL 19 image — volume backups work today. Keep exactly one replica.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `postgres:19.0-alpine` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | Asia/Jakarta | Optional. Time zone for timestamps; change to the deployer's zone. |
| `POSTGRES_DB` | appdb | Required. Application database created on first initialization. |
| `DATABASE_URL` | - | Client interface: private connection URL, free within the project. |
| `POSTGRES_USER` | (secret) | Required. Database owner username, referenced by the client variables below. |
| `POSTGRES_PASSWORD` | (secret) | Required. Generated administrator password - seal this variable; referenced by everything else. |
| `DATABASE_PUBLIC_URL` | - | Client interface: public connection URL through the TCP proxy (resolves once Public Access is enabled; egress-billed). |
| `POSTGRES_INITDB_ARGS` | --data-checksums | Recommended. Enables data checksums at initialization, so silent storage corruption is detected and pg_verifybackup can be used. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/postgres-19)
