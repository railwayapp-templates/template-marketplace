# Deploy Helpdesk | Frappe's Open-Source Zendesk Alternative on Railway

Frappe Helpdesk: ticketing, SLAs, agent portal and nightly backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/helpdesk)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/helpdesk?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=helpdesk)

[Frappe Helpdesk](https://frappe.io/helpdesk) is the open-source customer support desk from the makers of ERPNext: email tickets, SLAs with first-response and resolution targets, canned responses, assignment rules, a customer portal and a knowledge base, in a modern Vue agent UI. No per-agent fees. This template runs it the way `bench setup production` runs it on a server, with nightly backups and upgrades handled for you.

The stack is three pieces: Helpdesk, a private MariaDB, and a Railway bucket for backups.

- **Everything Frappe runs, in one service.** nginx on the public port, gunicorn, the socket.io realtime server (live ticket updates for agents), background workers, the scheduler (SLA timers, email pulls), and Redis for the cache and job queue. They all need the same `sites/` folder, and a Railway volume attaches to one service, so they run together.
- **Locked down from the first second.** The site is created on first boot with a generated `Administrator` password, never `admin`/`admin`. MariaDB has no public proxy, and the realtime server only accepts connections from your own domain.
- **Nightly backups.** Every night at 03:00 UTC the database, the attachments and the site config go to the bundled bucket, one tar per weekday, so the last 7 days are always there. `erpnext-restore` puts one back, into this deployment or a new one.
- **Upgrades that migrate themselves.** The first boot of a new version backs up the database and runs `bench migrate` before serving the site.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8.10` | Database |
| Helpdesk | [two-workspaces/erpnext](https://github.com/two-workspaces/erpnext) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `PORT` | Helpdesk | 8080 | Port nginx listens on in front of Helpdesk - leave as is |
| `DB_HOST` | Helpdesk | - | MariaDB host - private network only, leave as is |
| `DB_PORT` | Helpdesk | 3306 | MariaDB port |
| `S3_BUCKET` | Helpdesk | - | Backup bucket name. Empty = no nightly backups |
| `S3_REGION` | Helpdesk | - | Backup bucket region |
| `ERPNEXT_URL` | Helpdesk | - | Public URL for links in emails and PDFs - set it to your custom domain when you add one |
| `FRAPPE_APPS` | Helpdesk | telephony helpdesk | Frappe apps built into the image - leave as is |
| `S3_ENDPOINT` | Helpdesk | - | Nightly backups go to the bundled bucket - leave as is |
| `DB_ROOT_PASSWORD` | Helpdesk | (secret) | MariaDB root password, used to create the site's database - leave as is |
| `S3_ACCESS_KEY_ID` | Helpdesk | - | Backup bucket credentials |
| `ERPNEXT_BG_WORKERS` | Helpdesk | - | Background job workers. Empty = auto: 2, or 1 on plans under 2 GB RAM |
| `ERPNEXT_WEB_WORKERS` | Helpdesk | - | Web worker processes (4 threads each). Empty = auto: 2, or 1 on plans under 2 GB RAM |
| `FRAPPE_INSTALL_APPS` | Helpdesk | helpdesk | Apps installed on the site - leave as is |
| `S3_SECRET_ACCESS_KEY` | Helpdesk | (secret) | Backup bucket credentials |
| `ERPNEXT_ADMIN_PASSWORD` | Helpdesk | (secret) | Password for the 'Administrator' login, set on first boot only - change it in Helpdesk afterwards |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --skip-character-set-client-handshake`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/api/method/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/frappe/frappe-bench/sites`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/helpdesk)
