# Deploy Typesense Hugo on Railway

Instant search for Hugo static sites with InstantSearch.js

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-typesense-for-hugo-sites)

## About

This template runs a self-hosted Typesense node on Railway to add instant search to Hugo docs, blogs, or knowledge bases.

Your search index is the part of a Hugo site nobody notices until a docs reader types a word and gets nothing back.

The service builds from the Shinyduo/typesense-railway repo: Typesense 30 behind a small Caddy proxy on PORT 8080, forwarding to 127.0.0.1:8118.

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

[View on Railway →](https://railway.com/deploy/deploy-typesense-for-hugo-sites)
