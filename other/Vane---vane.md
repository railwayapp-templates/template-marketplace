# Deploy Vane on Railway

Vane | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vane)

## About

Vane is an open-source, production-grade self-hosted application. Vane is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions Vane on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vane | `itzcrazykns1337/vane:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/vane/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/vane)
