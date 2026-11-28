# Deploy Certimate on Railway

Certimate | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/certimate)

## About

certimate is an open-source, production-grade self-hosted application. certimate is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions certimate on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| certimate | `certimate/certimate:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/pb_data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/certimate)
