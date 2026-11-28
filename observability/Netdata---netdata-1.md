# Deploy Netdata on Railway

Real-time infrastructure monitoring with per-second metrics and alerts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/netdata-1)

## About

[Netdata](https://github.com/netdata/netdata) is an open-source monitoring agent that collects thousands of metrics per second with zero configuration and shows them in a live dashboard.

This template runs the official `netdata/netdata:stable` image with a persistent volume at `/var/lib/netdata`. It starts with the default configuration and monitors the container it runs in; metric history survives redeploys. Add collectors or stream data from other Netdata agents through its configuration.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Netdata | `netdata/netdata:stable` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/netdata`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/netdata-1)
