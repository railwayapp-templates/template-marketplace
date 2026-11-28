# Deploy Cpa-manager-plus on Railway

Cpa-manager-plus | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cpa-manager-plus)

## About

CPA-Manager-Plus is an open-source, production-grade self-hosted application. CPA-Manager-Plus is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions CPA-Manager-Plus on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| cpa-manager-plus | `seakee/cpa-manager-plus:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/cpa-manager-plus)
