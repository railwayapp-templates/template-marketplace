# Deploy Listmonk High-Volume Newsletter Engine (Go + PostgreSQL) on Railway

Self-hosted Go + Postgres newsletter engine for external SMTP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/listmonk-high-volume-newsletter-engine-g)

## About

> **Transparency Notice:** Maintained by [TCO Audit](https://tcoaudit.com/tco-calculator). Provisioning links via `tcoaudit.com/go/*` may earn a partner referral commission at zero extra cost to you.

Deploy a high-throughput, self-hosted **Listmonk** newsletter and mailing list manager powered by a single compiled Go binary and PostgreSQL—eliminating per-subscriber SaaS taxes and cutting 36-month email marketing TCO by **70%–90%** when paired with an external SMTP relay.

Hosting Listmonk separates campaign orchestration, subscriber segmentation, and analytics from raw SMTP delivery. This template provisions two pre-wired services ready for immediate production use:

1. **`listmonk`** — High-performance Go web UI, REST API, and campaign worker (`listmonk/listmonk:latest`) configured with idempotent auto-install (`./listmonk --install --idempotent --yes && ./listmonk`), `/api/health` healthcheck, persistent `/listmonk/uploads` volume, and auto-generated `LISTMONK_ADMIN_PASSWORD`.
2. **`Postgres`** — Durable PostgreSQL 18 database with persistent `/var/lib/postgresql/data` storage for subscribers, lists, templates, and campaign analytics.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| listmonk/listmonk:latest | `listmonk/listmonk:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | listmonk/listmonk:latest | 9000 | HTTP port exposed by Listmonk web UI and API (9000). |
| `LISTMONK_db__host` | listmonk/listmonk:latest | - | PostgreSQL hostname automatically linked from the Postgres service. |
| `LISTMONK_db__port` | listmonk/listmonk:latest | - | PostgreSQL port automatically linked from the Postgres service. |
| `LISTMONK_db__user` | listmonk/listmonk:latest | (secret) | PostgreSQL username automatically linked from the Postgres service. |
| `LISTMONK_ADMIN_USER` | listmonk/listmonk:latest | (secret) | Initial administrator username for the Listmonk dashboard. |
| `LISTMONK_app__address` | listmonk/listmonk:latest | 0.0.0.0:9000 | Bind address and port for the Listmonk HTTP server. |
| `LISTMONK_db__database` | listmonk/listmonk:latest | - | PostgreSQL database name automatically linked from the Postgres service. |
| `LISTMONK_db__password` | listmonk/listmonk:latest | (secret) | PostgreSQL password automatically linked from the Postgres service. |
| `LISTMONK_db__ssl_mode` | listmonk/listmonk:latest | disable | SSL mode for internal Railway PostgreSQL connection (disable for private network). |
| `LISTMONK_ADMIN_PASSWORD` | listmonk/listmonk:latest | (secret) | Auto-generated 24-character administrator password for the Listmonk dashboard. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Start command:** `sh -c './listmonk --install --idempotent --yes && ./listmonk'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/listmonk/uploads`
- **Volume:** `/var/lib/postgresql/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/listmonk-high-volume-newsletter-engine-g)
