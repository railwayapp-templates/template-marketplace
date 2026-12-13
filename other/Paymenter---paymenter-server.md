# Deploy Paymenter on Railway

Hosting billing panel and storefront: invoices, tickets, Pterodactyl

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paymenter-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paymenter-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=paymenter)

[Paymenter](https://github.com/Paymenter/Paymenter) is an open-source billing panel and storefront for hosting companies: a shop with categories and products, checkout, recurring invoices, credits, coupons, a client area with services and support tickets, and server extensions that create, suspend and delete the server when an order is paid, renewed or cancelled, for Pterodactyl and Convoy, Virtualizor, VirtFusion, cPanel, Plesk, DirectAdmin and Enhance. Payments go through Stripe, PayPal or Mollie. This template runs Paymenter 1.6 from the official image, pinned to a release, on a private MariaDB and Redis, with your admin account created before the shop goes public.

The stack is three services: Paymenter (nginx, PHP-FPM, the queue worker and the scheduler in one container, from the official `ghcr.io/paymenter/paymenter` image), MariaDB and Redis. Neither database has a public address.

- **Admin created before the shop opens.** Upstream leaves the first admin to a shell command. This template creates it on the first boot from `PAYMENTER_ADMIN_EMAIL` and a generated `PAYMENTER_ADMIN_PASSWORD`, before the web server starts. Paymenter has no web installer.
- **Customers can sign up; they never get admin.** It's a storefront, so registration stays open. A registered customer has no role and gets 403 on `/admin`. Turn registration off under Admin > Settings > Other if you only sell to existing clients.
- **Behind Railway's edge.** Links, redirects and cookies use your https address (`APP_URL`, applied to Settings > General > App URL on every boot), and Paymenter sees each visitor's real IP for login throttling and session locks.
- **One volume.** Uploads (logos, ticket attachments, invoice PDFs), installed extensions and themes, logs and a copy of the app key live on `/data`. The bundled extensions and themes are refreshed from the image on every boot; ones you add from the marketplace stay.
- **Queue and scheduler included.** The queue worker sends mail and provisions servers; the scheduler runs the daily billing job (invoices, reminders, suspensions) inside the same container.
- **A page instead of a crash loop.** A wrong variable, a changed app key, too little memory or an unreachable database shows a page saying what to fix, and the deploy stays up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8.10` | Database |
| Redis | `redis:8.12.2-alpine` | Database |
| Paymenter | [two-workspaces/paymenter](https://github.com/two-workspaces/paymenter) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_USER` | MariaDB | (secret) | Database user for Paymenter |
| `MARIADB_DATABASE` | MariaDB | paymenter | Database name |
| `MARIADB_PASSWORD` | MariaDB | (secret) | Auto-generated database password |
| `MARIADB_AUTO_UPGRADE` | MariaDB | 1 | Upgrade the system tables after a MariaDB version bump |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated |
| `PORT` | Paymenter | 8080 | Port nginx listens on - leave as is |
| `APP_KEY` | Paymenter | - | Encrypts saved gateway keys and passwords, generated - never change it |
| `APP_URL` | Paymenter | - | Public address of the shop; set it to https://your.domain if you add a custom domain, then redeploy |
| `DB_HOST` | Paymenter | - | MariaDB host - private network only, leave as is |
| `DB_PORT` | Paymenter | 3306 | MariaDB port - leave as is |
| `REDIS_HOST` | Paymenter | - | Redis host - private network only, leave as is |
| `REDIS_PORT` | Paymenter | 6379 | Redis port - leave as is |
| `DB_DATABASE` | Paymenter | - | Database name - wired to the bundled MariaDB, leave as is |
| `DB_PASSWORD` | Paymenter | (secret) | Database password - wired to the bundled MariaDB, leave as is |
| `DB_USERNAME` | Paymenter | (secret) | Database user - wired to the bundled MariaDB, leave as is |
| `REDIS_PASSWORD` | Paymenter | (secret) | Redis password - wired to the Redis service, leave as is |
| `PAYMENTER_ADMIN_EMAIL` | Paymenter | admin@example.com | Admin login email, created on first boot only - change it later under Account |
| `PAYMENTER_ADMIN_PASSWORD` | Paymenter | (secret) | Admin password (12+ characters), set on first boot only - change it later under Account > Security |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data`
- **Volume:** `/var/lib/mysql`
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no --maxmemory 64mb --maxmemory-policy allkeys-lru'`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/paymenter-server)
