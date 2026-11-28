# Deploy FalkorDB on Railway

Fast graph database with a built-in web browser UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/falkordb-2)

## About

[FalkorDB](https://github.com/FalkorDB/FalkorDB) is a low-latency graph database built on GraphBLAS. It speaks the Redis protocol and the openCypher query language, and is popular as a knowledge-graph store for GraphRAG and AI agents.

This template runs the official `falkordb/falkordb` image with a persistent volume at `/var/lib/falkordb/data`, so graphs survive redeploys. The public URL opens the bundled FalkorDB Browser, where you can run Cypher queries and explore graphs visually. A random database password is generated: read `DB_PASSWORD` in the service's Variables tab, then sign in to the browser with host `localhost`, port `6379`, username `default` and that password. The database itself listens on port 6379 inside Railway's private network; other services in the same project can reach it at `.railway.internal:6379` with any Redis or FalkorDB client using the same password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| FalkorDB | `falkordb/falkordb` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `AUTH_SECRET` | (secret) |
| `DB_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/falkordb/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/falkordb-2)
