# Deploy Metabase on Railway

Self-hosted Tableau alternative — dashboards, charts, SQL & team analytics.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-2)

## About

Metabase is an open-source business intelligence tool: connect a database, and your team asks questions of it through a point-and-click query builder, saved charts and shared dashboards — no SQL required, though SQL is there when you want it. It's the self-hosted answer to Looker, Tableau or Mode, and this template deploys it with its own Postgres already attached.

Metabase keeps two kinds of data apart, and getting that distinction right is most of what hosting it involves. The **application database** stores your questions, dashboards, users and permissions. The **data sources** are the databases you actually analyse, which you connect from the admin UI after first login.

Out of the box Metabase uses an embedded H2 file for its application database. That is fine on a laptop and a liability on a server: H2 corrupts under container restarts and cannot be backed up cleanly. This template provisions a real Postgres instance and points Metabase at it through `MB_DB_TYPE`, `MB_DB_HOST`, `MB_DB_PORT`, `MB_DB_USER`, `MB_DB_PASS` and `MB_DB_DBNAME`, all referencing the Postgres service over Railway's private network. Your dashboards survive every redeploy.

First boot takes a few minutes while Metabase initialises its schema. That is normal and happens once.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| metabase-railway | [Amritasha/metabase-railway](https://github.com/Amritasha/metabase-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `PORT` | metabase-railway | 3000 | - |
| `MB_DB_TYPE` | metabase-railway | postgres | - |
| `MB_DB_USER` | metabase-railway | (secret) | - |
| `MB_JETTY_HOST` | metabase-railway | 0.0.0.0 | - |
| `MB_JETTY_PORT` | metabase-railway | 3000 | - |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/metabase-2)
