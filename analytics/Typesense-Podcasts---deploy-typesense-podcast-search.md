# Deploy Typesense Podcasts on Railway

Episode and transcript search with timestamps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-typesense-podcast-search)

## About

This template runs Typesense 30 behind Caddy on Railway, wired for spoken-word search: an episodes collection plus transcript chunks that map hits to timestamps. Built for podcast teams that want deep links to the exact sentence.

The template runs Shinyduo/typesense-railway: a Typesense 30 image behind a small Caddy proxy on Railway's PORT that forwards to Typesense on 127.0.0.1:8118. Episodes and transcript chunks live on your own volume, set through TYPESENSE_DATA_DIR.

Railway covers TLS, the public domain, restarts, and the volume mount. You still own the data: swap TYPESENSE_API_KEY for a long random value right after deploy and hand clients scoped search-only keys.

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

[View on Railway →](https://railway.com/deploy/deploy-typesense-podcast-search)
