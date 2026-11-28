# Deploy Typesense on Railway

Fast open-source search engine with typo tolerance, API-key protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/typesense-1)

## About

[Typesense](https://github.com/typesense/typesense) is an open-source, typo-tolerant search engine: you index JSON documents into collections and query them over a simple REST API.

This template runs the official `typesense/typesense:29.0` image with a persistent volume at `/data`, so collections and indexes survive redeploys. The server is protected by an admin API key that Railway generates for you: open the service's Variables tab and copy `TYPESENSE_API_KEY`, then send it in the `X-TYPESENSE-API-KEY` header (or use it to create scoped search-only keys). The health endpoint is `/health`. The server listens on port 8108 and is reachable at the generated public HTTPS domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Typesense | `typesense/typesense:29.0` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `TYPESENSE_API_KEY` | (secret) |

## Configuration

- **Start command:** `/opt/typesense-server --data-dir /data --api-key "$TYPESENSE_API_KEY" --api-port 8108 --thread-pool-size 32 --enable-cors`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/typesense-1)
