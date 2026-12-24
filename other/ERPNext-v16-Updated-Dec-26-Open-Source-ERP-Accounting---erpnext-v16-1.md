# Deploy ERPNext v16 [Updated Dec '26] (Open-Source ERP & Accounting) on Railway

Open-source ERP & accounting (ERPNext v16), nightly encrypted S3 backups

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/erpnext-v16-1)

## About

ERPNext is a full open-source ERP (accounting, invoicing, inventory, sales, purchasing, manufacturing, projects, HR) built on the Frappe framework: a self-hosted alternative to Odoo, SAP Business One or NetSuite.

This template runs the official ERPNext 16.60 image **pinned by digest** in one lean container (web, socket.io, worker, scheduler and nginx under supervisord) with MariaDB 11.8 and Redis. The site is created automatically on first boot, nightly backups are written to the volume, and an optional encrypted copy can go to any S3 bucket (R2, B2, AWS, Railway). A one-command restore script is included.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ERPNext | [TalhaRamzan/railway-erpnext-v16](https://github.com/TalhaRamzan/railway-erpnext-v16) | Web service |
| Redis | `redis:8.6.8@sha256:8b30009c0de4fdb3fb67deb8afab050fe454e9b233c6a2c142ec34fcc51fa7f5` | Database |
| MariaDB | [TalhaRamzan/railway-erpnext-v16](https://github.com/TalhaRamzan/railway-erpnext-v16) (root: /mariadb) | Database |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `ADMIN_PASSWORD` | ERPNext | (secret) |
| `DB_ROOT_PASSWORD` | ERPNext | (secret) |
| `BACKUP_S3_PASSWORD` | ERPNext | (secret) |
| `REDIS_PASSWORD` | Redis | (secret) |
| `MARIADB_ROOT_PASSWORD` | MariaDB | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/frappe/frappe-bench/sites`
- **Start command:** `/bin/sh -c "chown -R redis:redis /data 2>/dev/null; exec docker-entrypoint.sh redis-server --requirepass \"$REDIS_PASSWORD\" --appendonly yes --dir /data"`
- **Volume:** `/data`
- **Volume:** `/var/lib/mysql`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/erpnext-v16-1)
