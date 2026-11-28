# Deploy Open Source POS on Railway

Self-hosted point of sale with inventory, receipts and reports on MySQL.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-pos-system)

## About

![Open Source Point of Sale emblem](https://cdn.jsdelivr.net/gh/opensourcepos/opensourcepos@master/branding/emblem.svg)

Open Source Point of Sale (OSPOS) is a free, web-based POS and inventory system for small shops, with **4,000+ GitHub stars** and over a decade of development. It covers the sales register, barcode scanning, stock, receipts, invoices, customers, suppliers, gift cards and reports. This template runs OSPOS on Railway with a MySQL 9.4 database, HTTPS, a generated admin password and persistent storage for item photos. Square for Retail Plus costs $49 per location per month and Shopify POS Pro $89. Self-hosted OSPOS has no subscription per register or location, and runs for about $10–20/month with your sales data in your own database.

---

A cloud POS is easy to start, but costs add up per location, per register and per add-on, and your sales history lives on someone else's platform. OSPOS is the opposite: a self-hosted web app that runs in any browser on a till PC, tablet or laptop, with a USB barcode scanner and receipt printer.

Deploying OSPOS safely isn't trivial, though. A fresh install ships with the published default login `admin` / `pointofsale` and runs its first migration from an unauthenticated page. Behind a proxy it can generate `http://` links, and its session checks break when the client IP changes. This template fixes all of that. Migrations run inside the container, the admin password is replaced with a generated one before the app serves anyone, HTTPS and real client IPs are detected correctly, and a health check confirms the database is readable.

**Your admin password is generated.** Copy `OSPOS_ADMIN_PASSWORD` from the opensourcepos service's Variables tab and sign in as `admin`. The container won't start without a password, so the public default never goes live.

**First boot takes a few minutes.** OSPOS runs about 90 database migrations on the first start, so the health check allows up to 10 minutes. Later deploys start in seconds.

Typical cost: **~$10–20/month** on Railway for the app and MySQL. MySQL is tuned with a 1 GB buffer pool for speed, and you can lower it for a very small shop. Square for Retail Plus is $49 per location per month.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MySQL | `mysql:9.4` | Database |
| opensourcepos | [gridalpha/opensourcepos-railway](https://github.com/gridalpha/opensourcepos-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MYSQLHOST` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPORT` | MySQL | 3306 | Data panel alias, not read by the server |
| `MYSQLUSER` | MySQL | root | Data panel alias for the superuser |
| `MYSQL_URL` | MySQL | - | Private connection string |
| `MYSQLDATABASE` | MySQL | - | Data panel alias, not read by the server |
| `MYSQLPASSWORD` | MySQL | (secret) | Data panel alias, not read by the server |
| `MYSQL_DATABASE` | MySQL | railway | Database created on first boot |
| `MYSQL_ROOT_PASSWORD` | MySQL | (secret) | Superuser password, read by the server |
| `PORT` | opensourcepos | 8080 | Port the POS web server listens on; the Railway domain points here. Leave it at 8080. |
| `PHP_TIMEZONE` | opensourcepos | UTC | Time zone printed on receipts and used in reports. |
| `MYSQL_DB_NAME` | opensourcepos | - | MySQL database name from the MySQL service, filled in automatically. |
| `CI_ENVIRONMENT` | opensourcepos | production | Runs the app in production mode. |
| `ENCRYPTION_KEY` | opensourcepos | - | Generated key that encrypts stored data. Never change it once in use. |
| `MYSQL_PASSWORD` | opensourcepos | (secret) | MySQL password from the MySQL service, filled in automatically. |
| `MYSQL_USERNAME` | opensourcepos | (secret) | MySQL user from the MySQL service, filled in automatically. |
| `MYSQL_HOST_NAME` | opensourcepos | - | Private address of the MySQL service. |
| `OSPOS_LOG_THRESHOLD` | opensourcepos | 4 | How much the app logs; 9 logs everything. |
| `OSPOS_ADMIN_PASSWORD` | opensourcepos | (secret) | Generated password for the admin account; copy it from here to sign in. |
| `OSPOS_ADMIN_USERNAME` | opensourcepos | (secret) | Admin account whose password is set from OSPOS_ADMIN_PASSWORD on start. |
| `ALLOWED_HOSTNAMES_EXTRA` | opensourcepos | - | Optional: add your custom domain here so the app accepts it. |

## Configuration

- **Start command:** `docker-entrypoint.sh mysqld --innodb-use-native-aio=0 --disable-log-bin --performance_schema=0 --innodb-buffer-pool-size=1G`
- **Volume:** `/var/lib/mysql`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/public/uploads`

**Category:** Other · **Languages:** Shell, PHP, Dockerfile

[View on Railway →](https://railway.com/deploy/self-hosted-pos-system)
