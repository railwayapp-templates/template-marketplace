# Deploy ClickHouse on Railway

ClickHouse OLAP database on tested LTS with persistent volume and auth

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickhouse-1)

## About

ClickHouse is an open-source column-oriented database for real-time analytics. It runs analytical queries over billions of rows in seconds, compresses data 5–10x, and speaks SQL over a simple HTTP interface, so almost any language or BI tool can use it.

This template runs the official ClickHouse server image on Railway (LTS release 26.8, prebuilt, no build step), with a persistent volume for your data. User, password and database are created on first start, and the template exposes ready-made connection URLs for other services in your project and for clients outside Railway. ClickHouse's high-volume internal log tables are switched off and the useful ones are kept for 7 days, so the volume holds your data, not diagnostics. A `/ping` healthcheck and restart-on-failure policy keep the service available.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `clickhouse/clickhouse-server:26.8` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8123 | - |
| `CLICKHOUSE_DB` | railway | Database to create on startup |
| `CLICKHOUSE_URL` | - | Connection URL for other services in the project (private network) |
| `CLICKHOUSE_USER` | (secret) | User name to create (replaces 'default' user) |
| `CLICKHOUSE_PASSWORD` | (secret) | User password |
| `CLICKHOUSE_PUBLIC_URL` | - | Connection URL from outside Railway (public domain, HTTPS) |
| `CLICKHOUSE_SKIP_USER_SETUP` | 0 | Skip all user configuration. WARNING: Makes default user accessible without password |
| `CLICKHOUSE_ACCESS_MANAGEMENT` | 0 | Grant user access management privileges |

## Configuration

- **Start command:** `/bin/sh -c 'if [ -n "$RAILWAY_CH_SYSTEM_LOGS_XML" ]; then printf "%s" "$RAILWAY_CH_SYSTEM_LOGS_XML" > /etc/clickhouse-server/config.d/railway-system-logs.xml; fi; exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/clickhouse-1)
