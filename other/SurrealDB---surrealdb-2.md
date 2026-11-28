# Deploy SurrealDB on Railway

Multi-model database with an HTTP and WebSocket API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/surrealdb-2)

## About

[SurrealDB](https://github.com/surrealdb/surrealdb) is a multi-model database for documents, graphs and relational data, queried with SurrealQL over HTTP or WebSocket.

This template runs the official `surrealdb/surrealdb:latest-dev` image (the variant with a shell) on RocksDB storage in a persistent volume at `/data`. The root user is `root`; the password is the generated `SURREAL_PASS` variable on the service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| SurrealDB | `surrealdb/surrealdb:latest-dev` | Web service |

## Configuration

- **Start command:** `sh -c 'exec /surreal start --user root --pass "$SURREAL_PASS" --bind 0.0.0.0:8000 rocksdb:/data/db'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/surrealdb-2)
