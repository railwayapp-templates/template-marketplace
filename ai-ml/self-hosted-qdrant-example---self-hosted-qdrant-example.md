# Deploy self-hosted-qdrant-example on Railway

Deploy a private Qdrant vector database with a sample app on Railway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/self-hosted-qdrant-example)

## About

This template deploys one Qdrant service, a Railway Volume mounted at `/qdrant/storage`, and a small Node.js app that can seed and query a sample four-dimensional collection. The app reaches Qdrant through Railway private networking. Qdrant is not exposed publicly. The demo app receives a public HTTPS endpoint so you can use its seed and search controls in a browser.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| qdrant | `qdrant/qdrant:v1.20.1` | Database |
| qdrant-demo-app | [WillRaphaelson/railway-vector-search-qdrant](https://github.com/WillRaphaelson/railway-vector-search-qdrant) | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `PORT` | qdrant | 6333 |
| `QDRANT__SERVICE__API_KEY` | qdrant | (secret) |
| `PORT` | qdrant-demo-app | 3000 |
| `QDRANT_API_KEY` | qdrant-demo-app | (secret) |

## Configuration

- **Healthcheck:** `/readyz`
- **Volume:** `/qdrant/storage`
- **Start command:** `node server.mjs`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/self-hosted-qdrant-example)
