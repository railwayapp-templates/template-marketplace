# Deploy Databunker on Railway

Databunker production deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/databunker)

## About

Databunker is an open-source, production-grade self-hosted application. Databunker is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions Databunker on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| databunker | `securitybunker/databunker:latest` | Web service |
| mysql | `mysql/mysql-server` | Database |
| databunker-init | `securitybunker/databunker:latest` | Worker |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/mysql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/databunker)
