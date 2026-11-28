# Deploy ClickHouse on Railway

Self-hosted ClickHouse: a fast column database for real-time analytics.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickhouse-database)

## About

![ClickHouse logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/clickhouse.png)

ClickHouse is the open-source columnar database built for real-time analytics, with **50,000+ GitHub stars**. It scans billions of rows per second on modest hardware, which is why teams use it for product analytics, logs, observability and dashboards that must answer instantly. This template runs the official ClickHouse server on Railway with a persistent volume, a generated password, HTTPS on the HTTP interface and sensible logging defaults that keep disk use under control. ClickHouse Cloud bills compute by the hour. A dedicated instance on Railway costs about $10–20/month for small workloads, with a predictable bill and your data on your own volume.

---

ClickHouse is fast because it stores each column separately, compresses aggressively and processes data in vectorised batches. That makes it ideal for aggregations over huge tables: event streams, logs, metrics, clickstreams and time series. Running it well means persistent storage, authentication, a reachable endpoint and keeping its own system logs from quietly filling the disk.

That last point is easy to miss. By default, ClickHouse writes many internal diagnostic tables that can grow to gigabytes on a busy server. This template disables the noisiest of them (trace, text and metric logs, among others) and keeps only the useful ones (query, part and error logs) for 7 days. On Railway, you also get HTTPS on the public endpoint, private networking for your apps, and a volume you can back up from the dashboard.

**HTTP interface, not the native protocol.** The template exposes ClickHouse's HTTP interface (port 8123 inside Railway, HTTPS on 443 publicly). Most drivers, BI tools and HTTP clients support it. Tools that need the native TCP protocol on port 9000 can connect from inside your Railway project, or through a TCP proxy you add.

Typical cost: **~$10–20/month** on Railway for a small instance, depending on RAM and data size. ClickHouse Cloud is usage-based, with compute from about $0.39 per unit-hour on its Enterprise tier.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `clickhouse/clickhouse-server:25.8` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOST` | - | Private ClickHouse HTTP API host |
| `PORT` | 8123 | Private ClickHouse HTTP API port |
| `HOST_PORT` | - | Private ClickHouse HTTP API host:port |
| `PUBLIC_HOST` | - | Public ClickHouse HTTP API host |
| `PUBLIC_PORT` | 443 | Public ClickHouse HTTP API port |
| `DATABASE_URL` | - | Private database URL |
| `CLICKHOUSE_DB` | railway | Default database name |
| `CLICKHOUSE_USER` | (secret) | Name of ClickHouse user |
| `PUBLIC_HOST_PORT` | - | Public ClickHouse HTTP API host:port |
| `DATABASE_JDBC_URL` | - | Private database JDBC URL |
| `CLICKHOUSE_PASSWORD` | (secret) | Password for ClickHouse user |
| `PUBLIC_DATABASE_URL` | - | Private database URL |
| `PUBLIC_DATABASE_JDBC_URL` | - | Private database JDBC URL |
| `CLICKHOUSE_EXTRA_USERS_XML` | - | Extra users and profiles XML, written to users.d |
| `CLICKHOUSE_EXTRA_CONFIG_XML` | - | Extra server config XML, written to config.d |
| `CLICKHOUSE_LOG_RETENTION_DAYS` | 7 | Days to keep query, part and error logs |

## Configuration

- **Start command:** `/bin/sh -c 'if [ -n "$CLICKHOUSE_EXTRA_CONFIG_XML" ]; then printf "%s\n" "$CLICKHOUSE_EXTRA_CONFIG_XML" > /etc/clickhouse-server/config.d/zz-extra.xml; fi; if [ -n "$CLICKHOUSE_EXTRA_USERS_XML" ]; then printf "%s\n" "$CLICKHOUSE_EXTRA_USERS_XML" > /etc/clickhouse-server/users.d/zz-extra.xml; fi; exec /entrypoint.sh'`
- **Healthcheck:** `/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/clickhouse-database)
