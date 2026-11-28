# Deploy kill bill on Railway

[2026-11-04] Kill Bill 0.24.22 + Kaui 4.0.31. Fixed DB URLs.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/oeQY9c)

## About

Template deploys MariaDB, killbill api server and the web interface for management. You can leave all env variables as is.
Initial credentials are admin:password
Please contact beuz at discord if something's not working properly and I'll try to fix it.

This template deploys everything needed to run Kill Bill on Railway.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| killbill | `killbill/killbill:0.24.22` | Worker |
| kaui | `killbill/kaui:4.0.31` | Web service |
| MariaDB | `killbill/mariadb:0.24` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | killbill | 8080 | default port |
| `KILLBILL_DAO_URL` | killbill | - | Kill Bill DB (private network) |
| `KILLBILL_DAO_USER` | killbill | (secret) | default user |
| `KILLBILL_CATALOG_URI` | killbill | SpyCarAdvanced.xml | Just default config. |
| `KILLBILL_DAO_PASSWORD` | killbill | (secret) | maria db root password |
| `PORT` | kaui | 8080 | defaul port |
| `KAUI_KILLBILL_URL` | kaui | - | Kill Bill API (private network) |
| `KAUI_CONFIG_DAO_URL` | kaui | - | Kaui DB (private network) |
| `KAUI_CONFIG_DAO_USER` | kaui | (secret) | default user |
| `KAUI_CONFIG_DAO_PASSWORD` | kaui | (secret) | Mariadb root password |
| `MYSQL_ROOT_PASSWORD` | MariaDB | (secret) | default password |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/oeQY9c)
