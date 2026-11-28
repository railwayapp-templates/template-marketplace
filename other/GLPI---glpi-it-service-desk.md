# Deploy GLPI on Railway

Run an ITIL help desk and track every IT asset in one open source app.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/glpi-it-service-desk)

## About

![GLPI logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/glpi.svg)

GLPI is an open source **IT service management and asset management** platform used by IT teams, schools and public bodies around the world. It combines an ITIL service desk for incidents, requests, problems and changes with a full inventory of computers, network gear, phones, printers, software and licenses, plus contracts, suppliers, a knowledge base and project tracking. It is GPL-3.0 licensed with about 6,600 GitHub stars, maintained by Teclib, and 12.0.2 shipped in November 2026. This template runs the official GLPI 11.0 image on Railway with MySQL 9.4, Redis for caching, a persistent volume, a secure admin password, and the demo accounts disabled before the site goes live. Jira Service Management Standard costs about $20–25 per agent per month. GLPI on Railway costs about $10–15/month no matter how many technicians you add.

---

IT teams usually juggle a ticket tool, an inventory spreadsheet and a folder of license keys. Commercial service desks bundle these but bill per agent, and the bill grows with every technician. GLPI gives you service desk and asset management together on a server you control.

**Service desk.** Incidents and requests with categories, priorities, SLAs and OLAs, escalation, approval workflows, satisfaction surveys and a self-service portal for end users.

**ITIL processes.** Problems and changes linked to tickets and assets, with impact analysis and planning.

**Asset inventory.** Computers, monitors, network devices, printers, phones, peripherals, racks and data center items, with full history. The GLPI Agent fills the inventory automatically.

**Software and licenses.** Track installations, license counts and expiry, and spot unlicensed software.

**Contracts and finance.** Suppliers, contracts, warranties, budgets and costs tied to assets and tickets.

**Knowledge base.** FAQ articles for users and internal notes for technicians, linked from tickets.

**Projects and planning.** Projects, tasks, Gantt views and technician planning.

**Dashboards and reports.** Configurable dashboards and reports on tickets, SLAs and inventory.

**Plugins.** Extend GLPI from its marketplace with forms, field additions, reports and integrations.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| glpi | [gridalpha/glpi-railway](https://github.com/gridalpha/glpi-railway) | Web service |
| Redis | `redis:8.2` | Database |
| MySQL | `mysql:9.4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | glpi | UTC | Server timezone, also PHP's date.timezone |
| `PORT` | glpi | 8080 | Apache listening port |
| `GLPI_DB_NAME` | glpi | glpi | Schema GLPI owns |
| `GLPI_DB_USER` | glpi | (secret) | Scoped role GLPI connects as |
| `GLPI_URL_BASE` | glpi | - | Public base URL for links and API |
| `GLPI_CACHE_DSN` | glpi | - | Redis application cache |
| `GLPI_DB_PASSWORD` | glpi | (secret) | Password for that scoped role |
| `GLPI_DB_ADMIN_URL` | glpi | - | Used once to create schema and role |
| `GLPI_ADMIN_PASSWORD` | glpi | (secret) | Initial password for the glpi super-admin |
| `GLPI_CRONTAB_ENABLED` | glpi | 1 | Run GLPI's scheduled-task worker |
| `GLPI_DEMO_DASHBOARDS` | glpi | 0 | Hide GLPI's sample dashboard figures |
| `REDISHOST` | Redis | - | Data panel alias, not read by the server |
| `REDISPORT` | Redis | 6379 | Data panel alias, not read by the server |
| `REDISUSER` | Redis | default | Data panel alias, not read by the server |
| `REDIS_URL` | Redis | - | Private connection string |
| `REDISPASSWORD` | Redis | (secret) | Data panel alias, not read by the server |
| `REDIS_PASSWORD` | Redis | (secret) | Auth password, read by the server |
| `MYSQLHOST` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPORT` | MySQL | 3306 | Data panel alias, not read by the server |
| `MYSQLUSER` | MySQL | root | Data panel alias, not read by the server |
| `MYSQL_URL` | MySQL | - | Private connection string |
| `MYSQLDATABASE` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPASSWORD` | MySQL | (secret) | Data panel alias, not read by the server |
| `MYSQL_DATABASE` | MySQL | railway | Database created on first boot |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Superuser password, read by the server |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/glpi`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/glpi-it-service-desk)
