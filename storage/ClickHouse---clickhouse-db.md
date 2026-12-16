# Deploy ClickHouse on Railway

ClickHouse server with a generated password, TLS and health checks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickhouse-db)

## About

ClickHouse is an open-source column-oriented database for analytics: it answers aggregations over billions of rows in real time and compresses data on disk. This template runs the official ClickHouse server 26.8 on a persistent volume, with a generated password, TLS and health checks already set up.

Hosting ClickHouse means running one server process with its data directory on a volume, a user with a password, and the two interfaces clients speak: HTTP on 8123 and the native protocol on 9000. This template adds what the upstream image leaves to you. The server refuses to start without a password. Logs go to stdout as JSON, so they show up in Railway's log view with their level. HTTPS on 8443 and the native protocol over TLS on 9440 are open next to the plain ports, signed by a private CA that stays on the volume. A health endpoint tells Railway when the server is ready. ClickHouse's own log tables do not fill the volume: the high-volume diagnostic ones are switched off and the others keep 7 days. The service has no public endpoint until you add one: a domain on port 8123 for the HTTP interface, or a TCP proxy for the native protocol.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `ghcr.io/railwayapp-templates/clickhouse-ha:26.8` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DATABASE_URL` | - | Private URL of the HTTP interface. |
| `CLICKHOUSE_DB` | railway | Database created on first boot. |
| `CLICKHOUSE_HOST` | - | Railway private domain name. |
| `CLICKHOUSE_PORT` | 8123 | HTTP interface port. |
| `CLICKHOUSE_USER` | (secret) | User created at boot. |
| `DATABASE_TCP_URL` | - | Private URL of the native protocol. |
| `CLICKHOUSE_PASSWORD` | (secret) | Password of the user. Applied on every boot, so changing it takes a redeploy. |
| `CLICKHOUSE_NATIVE_PORT` | 9000 | Native protocol port. |
| `CLICKHOUSE_EXTRA_CONFIG_XML` | - | Extra server configuration. The default switches the high-volume system log tables off; edit it to choose which ones the server writes. |
| `CLICKHOUSE_LOG_RETENTION_DAYS` | 7 | Days the server keeps the rows of its system log tables, such as the query log. |

## Configuration

- **Volume:** `/var/lib/clickhouse`

**Category:** Storage · **Verified:** Yes

[View on Railway →](https://railway.com/deploy/clickhouse-db)
