# Deploy Frappe HR on Railway

Frappe HR v16 on ERPNext: payroll, leave, attendance, nightly backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hrms)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/hrms?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=hrms)

[Frappe HR](https://frappe.io/hr) (HRMS) is the open-source HR and payroll suite built on Frappe and ERPNext: employees, attendance and check-ins, leave, shifts, expense claims, recruitment, appraisals and payroll with salary slips, plus a mobile-friendly employee app. No per-employee fees. This template runs Frappe HR v16 on ERPNext v16 the way `bench setup production` runs it on a server, with nightly backups and upgrades handled for you.

The stack is three pieces: Frappe HR, a private MariaDB, and a Railway bucket for backups.

- **Everything Frappe runs, in one service.** nginx on the public port, gunicorn, the socket.io realtime server, background workers, the scheduler (leave allocation, attendance and payroll jobs), and Redis for the cache and job queue. They all need the same `sites/` folder, and a Railway volume attaches to one service, so they run together.
- **Locked down from the first second.** The site is created on first boot with a generated `Administrator` password, never `admin`/`admin`. Public sign-up is off, MariaDB has no public proxy, and the realtime server only accepts connections from your own domain.
- **Nightly backups.** Every night at 03:00 UTC the database, the public and private files (employee documents, receipts) and the site config go to the bundled bucket, one tar per weekday, so the last 7 days are always there. `erpnext-restore` puts one back, into this deployment or a new one.
- **Upgrades that migrate themselves.** The first boot of a new version backs up the database and runs `bench migrate` before serving the site.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MariaDB | `mariadb:11.8.10` | Database |
| Frappe HR | [two-workspaces/erpnext](https://github.com/two-workspaces/erpnext) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) | Auto-generated root password |
| `PORT` | Frappe HR | 8080 | Port nginx listens on in front of Frappe HR - leave as is |
| `DB_HOST` | Frappe HR | - | MariaDB host - private network only, leave as is |
| `DB_PORT` | Frappe HR | 3306 | MariaDB port |
| `S3_BUCKET` | Frappe HR | - | Backup bucket name. Empty = no nightly backups |
| `S3_REGION` | Frappe HR | - | Backup bucket region |
| `ERPNEXT_URL` | Frappe HR | - | Public URL for links in emails and PDFs - set it to your custom domain when you add one |
| `FRAPPE_APPS` | Frappe HR | hrms | Frappe apps built into the image on top of ERPNext - leave as is |
| `S3_ENDPOINT` | Frappe HR | - | Nightly backups go to the bundled bucket - leave as is |
| `DB_ROOT_PASSWORD` | Frappe HR | (secret) | MariaDB root password, used to create the site's database - leave as is |
| `S3_ACCESS_KEY_ID` | Frappe HR | - | Backup bucket credentials |
| `ERPNEXT_BG_WORKERS` | Frappe HR | - | Background job workers. Empty = auto: 2, or 1 on plans under 2 GB RAM |
| `ERPNEXT_WEB_WORKERS` | Frappe HR | - | Web worker processes (4 threads each). Empty = auto: 2, or 1 on plans under 2 GB RAM |
| `S3_SECRET_ACCESS_KEY` | Frappe HR | (secret) | Backup bucket credentials |
| `ERPNEXT_ADMIN_PASSWORD` | Frappe HR | (secret) | Password for the 'Administrator' login, set on first boot only - change it in Frappe HR afterwards |

## Configuration

- **Start command:** `docker-entrypoint.sh mariadbd --datadir=/var/lib/mysql/data --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci --skip-character-set-client-handshake`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/api/method/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/frappe/frappe-bench/sites`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hrms)
