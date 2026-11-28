# Deploy Pulse on Railway

Pulse | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pulse)

## About

Pulse is an open-source, production-grade self-hosted application. Pulse is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions Pulse on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pulse | `rcourtman/pulse:6.8.0-rc.1` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/pulse)
