# Deploy Discount-bandit on Railway

Discount-bandit | Production Inventory & Price Tracker deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discount-bandit)

## About

Discount Bandit is an open-source, production-grade self-hosted application. Discount Bandit is an open-source application designed for reliable self-hosting.

This 1-click deployment template provisions Discount Bandit on Railway with zero manual configuration. The stack includes isolated container services, persistent volume storage to keep your application data safe across redeployments, and automatic SSL edge termination.

This deployment stack provisions an isolated container instance with automated health probes and persistent storage attached to ensure data integrity across platform redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| discount-bandit | `cybrarist/discount-bandit:v4` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `EXCHANGE_RATE_API_KEY` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/database/sqlite`

**Category:** Other

[View on Railway →](https://railway.com/deploy/discount-bandit)
