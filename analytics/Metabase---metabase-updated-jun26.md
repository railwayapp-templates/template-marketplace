# Deploy Metabase on Railway

Self-hosted Tableau alternative — dashboards, charts, SQL & team analytics.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-updated-jun26)

## About

Metabase is an open-source business intelligence tool: connect a database, and your team asks questions of it through a point-and-click query builder, saved charts and shared dashboards — no SQL required, though SQL is there when you want it. It's the self-hosted answer to Looker, Tableau or Mode, and this template deploys it with its own Postgres already attached.

Metabase keeps two kinds of data apart, and getting that distinction right is most of what hosting it involves. The **application database** stores your questions, dashboards, users and permissions. The **data sources** are the databases you actually analyse, which you connect from the admin UI after first login.

Out of the box Metabase uses an embedded H2 file for its application database. That is fine on a laptop and a liability on a server: H2 corrupts under container restarts and cannot be backed up cleanly. This template provisions a real Postgres instance and points Metabase at it through `MB_DB_TYPE`, `MB_DB_HOST`, `MB_DB_PORT`, `MB_DB_USER`, `MB_DB_PASS` and `MB_DB_DBNAME`, all referencing the Postgres service over Railway's private network. Your dashboards survive every redeploy.

First boot takes a few minutes while Metabase initialises its schema. That is normal and happens once.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| metabase-railway | [Amritasha/metabase-railway](https://github.com/Amritasha/metabase-railway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | metabase-railway | 3000 | Port the container listens on. Matches MB_JETTY_PORT and the service HTTP port. |
| `MB_DB_HOST` | metabase-railway | - | Postgres hostname for Metabase’s application database, over the private network. |
| `MB_DB_PASS` | metabase-railway | - | Postgres password, read from the Postgres service. Never set this by hand. |
| `MB_DB_PORT` | metabase-railway | - | Port the Postgres service listens on. |
| `MB_DB_TYPE` | metabase-railway | postgres | Use Postgres for Metabase’s own storage instead of the default embedded H2 database, which is not safe for production. |
| `MB_DB_USER` | metabase-railway | (secret) | Postgres username, read from the Postgres service. |
| `MB_DB_DBNAME` | metabase-railway | - | Name of the database holding Metabase’s questions, dashboards and users. |
| `MB_JETTY_HOST` | metabase-railway | 0.0.0.0 | Interface Metabase binds to. 0.0.0.0 so Railway’s proxy can reach it. |
| `MB_JETTY_PORT` | metabase-railway | 3000 | Port Metabase’s Jetty server listens on. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/metabase-updated-jun26)
