# Deploy Ech0 on Railway

Ech0 | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ech0)

## About

Ech0 is an open-source, production-grade self-hosted application. Ech0 is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions Ech0 on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ech0 | `sn0wl1n/ech0:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/ech0)
