# Deploy Odoo 19 Community on Railway

Self-hosted Odoo 19 Community: ERP, CRM, invoicing and inventory.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/odoo-erp-self-hosted)

## About

![Odoo logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/odoo.png)

Odoo is the world's most popular open-source business suite, with **55,000+ GitHub stars**: CRM, sales, invoicing, inventory, purchasing, projects, website, point of sale and dozens more apps that share one database. This template runs **Odoo 19 Community** on Railway in its production multi-process mode, behind an nginx proxy that handles live updates, with Postgres and a persistent filestore. Odoo's hosted Standard plan starts at about $31 per user per month in the US. Self-hosted Odoo Community has no per-user licence, and the whole server runs for about $15–25/month.

---

Self-hosting Odoo properly takes more than starting the container. Production mode uses separate processes, and live features (chat, notifications, live updates) are served by a different port, so you need a proxy that splits traffic by path. Odoo must not run as the database superuser. Memory limits and connection pools need sizing for the machine, and the filestore has to persist next to the database.

This template does all of that. The proxy routes `/websocket` correctly, so Discuss and live notifications work. Worker, memory and connection limits are tuned for a Railway container and Railway Postgres's connection limit. The database is created and initialised on first boot with no demo data. The database manager screens are disabled, so nobody can create, drop or download databases from the login page.

**Change the admin password straight away.** Odoo creates the first database with its standard login, **`admin` / `admin`**. Sign in, open **My Profile, Account Security**, and set a strong password before you do anything else. Nothing forces this, and the URL is public.

Typical cost: **~$15–25/month** on Railway for Odoo, the proxy and Postgres, with no per-user fees. Ten users on Odoo Online Standard cost about $310/month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| odoo | [gridalpha/odoo-railway](https://github.com/gridalpha/odoo-railway) (root: odoo) | Database |
| odoo-proxy | [gridalpha/odoo-railway](https://github.com/gridalpha/odoo-railway) (root: proxy) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | odoo | 8069 | HTTP port for Railway health check |
| `ODOO_ADMIN_PASSWD` | odoo | - | Master password for database create/backup/restore |
| `BOOTSTRAP_DATABASE_URL` | odoo | - | Superuser Postgres URL, used to create the odoo role and database. |
| `PORT` | odoo-proxy | 8080 | Port the public domain targets |
| `ODOO_UPSTREAM_HOST` | odoo-proxy | - | Private hostname of the Odoo service |
| `POSTGRES_DB` | Postgres | rRAILWAY_PRIVATE_DOMAINailway | Default database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string, use this from other services |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated superuser password |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public connection string over the TCP proxy, for external tools |

## Configuration

- **Healthcheck:** `/web/health`
- **Volume:** `/var/lib/odoo`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/odoo-erp-self-hosted)
