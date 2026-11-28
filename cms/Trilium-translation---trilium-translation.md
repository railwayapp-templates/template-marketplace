# Deploy Trilium-translation on Railway

Trilium-translation | Production Hierarchical Knowledge Base deployment sta

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/trilium-translation)

## About

trilium-translation is an open-source, production-grade self-hosted application. trilium-translation is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions trilium-translation on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| trilium-cn | `nriver/trilium-cn` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/root/trilium-data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/trilium-translation)
