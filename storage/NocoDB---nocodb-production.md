# Deploy NocoDB on Railway

Spreadsheet-style databases for your team, admin ready on first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nocodb-production)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/nocodb-production?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=nocodb-production)

[NocoDB](https://nocodb.com/) is an open-source Airtable alternative. It turns a database into a collaborative spreadsheet: tables with grid, kanban, gallery, form and calendar views, linked records, lookups and formulas, comments, automations, and a REST API for every table. This template runs NocoDB 2026.10.1 from the official image on its own Postgres 17, with the super admin account created on first boot.

The stack is two services: NocoDB and Postgres.

- **Upstream's image, unchanged.** NocoDB runs the official `nocodb/nocodb` image at a fixed release (2026.10.1), not `latest`. There is no wrapper: everything is configured with environment variables. Upgrading means changing the image tag.
- **Super admin ready on first boot.** NocoDB creates the super admin from `NC_ADMIN_EMAIL` and the generated `NC_ADMIN_PASSWORD`, so the sign-up page never hands the instance to whoever opens it first.
- **Postgres 17 for metadata and data.** NocoDB keeps its own metadata (bases, views, users) in Postgres, and new bases you create store their tables there too.
- **Attachments on a volume.** Files you upload to attachment fields are kept in NocoDB's data directory on its own volume, so they survive redeploys.
- **Lean by default.** NocoDB's JavaScript heap is capped at 512 MB, which keeps a fresh instance near 0.5 GB of RAM.
- **Healthchecked.** Railway's healthcheck calls `/api/v1/health`, which answers once NocoDB has started and connected to Postgres.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.11-alpine` | Database |
| NocoDB | `nocodb/nocodb:2026.10.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | nocodb | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | NocoDB | 8080 | HTTP port NocoDB listens on - leave as is. |
| `NC_DB` | NocoDB | - | Postgres connection for NocoDB's metadata and the default base (private network) |
| `NODE_OPTIONS` | NocoDB | --max-old-space-size=512 | Caps NocoDB's JavaScript heap at 512 MB so it idles at about 0.5 GB instead of 0.9 GB. Raise it (e.g. 1024) for big imports or many users. |
| `NC_PUBLIC_URL` | NocoDB | - | Public URL NocoDB uses in links, emails and shared views. Change it after adding a custom domain. |
| `NC_ADMIN_EMAIL` | NocoDB | - | Email for the super admin account, created on boot. You sign in with it. |
| `NC_ADMIN_PASSWORD` | NocoDB | (secret) | Super admin password, generated at deploy time. NocoDB applies it on every boot, so change it here rather than in the app. |
| `NC_AUTH_JWT_SECRET` | NocoDB | (secret) | Signs sign-in tokens. Changing it signs everyone out. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/usr/app/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/nocodb-production)
