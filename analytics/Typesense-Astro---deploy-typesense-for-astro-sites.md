# Deploy Typesense Astro on Railway

Instant search for Astro sites with the InstantSearch adapter

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-typesense-for-astro-sites)

## About

Search on an Astro site usually means a hosted crawler, a static index rebuilt each deploy, or your own engine.

Typesense Astro is a wiring pattern, not a product. The browser queries that collection through typesense-instantsearch-adapter and InstantSearch.js.

This template runs Typesense 30 behind a Caddy proxy on PORT 8080, forwarding to 127.0.0.1:8118. The index lives on the Railway volume at TYPESENSE_DATA_DIR.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| typesense-railway | [Shinyduo/typesense-railway](https://github.com/Shinyduo/typesense-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | PORT |
| `TYPESENSE_URL` | - | TYPESENSE_URL |
| `TYPESENSE_API_KEY` | (secret) | TYPESENSE_API_KEY |
| `TYPESENSE_DATA_DIR` | - | TYPESENSE_DATA_DIR |
| `TYPESENSE_PUBLIC_URL` | - | TYPESENSE_PUBLIC_URL |
| `TYPESENSE_THREAD_POOL_SIZE` | 64 | TYPESENSE_THREAD_POOL_SIZE |
| `TYPESENSE_NUM_COLLECTIONS_PARALLEL_LOAD` | 32 | TYPESENSE_NUM_COLLECTIONS_PARALLEL_LOAD |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/deploy-typesense-for-astro-sites)
