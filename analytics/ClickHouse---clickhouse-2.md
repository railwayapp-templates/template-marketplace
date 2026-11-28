# Deploy ClickHouse on Railway

Fast open-source column-oriented database for analytics

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/clickhouse-2)

## About

[ClickHouse](https://github.com/ClickHouse/ClickHouse) is a column-oriented SQL database built for real-time analytics over very large datasets.

This template runs the official `clickhouse/clickhouse-server:latest` image with a persistent volume at `/var/lib/clickhouse`. The `default` user is protected by a random `CLICKHOUSE_PASSWORD` generated into the service variables: read it in the Variables tab. The public URL exposes the HTTP interface (port 8123): check `/ping`, and run queries with `curl --user default: --data 'SELECT 1' https:///`. The native TCP protocol is not exposed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `clickhouse/clickhouse-server:latest` | Database |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CLICKHOUSE_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/clickhouse-2)
