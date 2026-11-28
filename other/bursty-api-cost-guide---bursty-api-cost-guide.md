# Deploy bursty-api-cost-guide on Railway

Deploy and Host a Bursty Node.js API with Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bursty-api-cost-guide)

## About

Deploy a conventional stateless HTTP API to explore resource consumption and compare it with an illustrative pricing model.

One Node.js service exposes /health and /api/example. An optional waitMs query parameter simulates I/O waiting. No database or external credentials are required. The included calculator and load runner are local tools, not extra deployed services.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| api | [WillRaphaelson/railway-bursty-api-cost-guide](https://github.com/WillRaphaelson/railway-bursty-api-cost-guide) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `NODE_ENV` | production |

## Configuration

- **Start command:** `npm start`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other · **Languages:** JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/bursty-api-cost-guide)
