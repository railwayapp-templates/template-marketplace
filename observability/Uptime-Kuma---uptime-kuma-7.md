# Deploy Uptime Kuma on Railway

Self-hosted uptime monitoring with status pages and alerts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/uptime-kuma-7)

## About

[Uptime Kuma](https://github.com/louislam/uptime-kuma) is a self-hosted monitoring tool: it checks your websites, APIs, ports and DNS records on a schedule and alerts you when something goes down.

This template runs the official `louislam/uptime-kuma:2` image with a persistent volume at `/app/data`, so monitors, history and settings survive redeploys. On first visit choose the built-in SQLite database (no separate database service needed), then create your admin account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Uptime Kuma | `louislam/uptime-kuma:2` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/uptime-kuma-7)
