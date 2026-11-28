# Deploy Typesense NL Search on Railway

Turn plain-English queries into filtered searches

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-typesense-natural-language-search)

## About

Typesense NL Search turns a query like "red running shoes under 100 dollars" into a normal filtered search on your own Typesense.

Your schema, indexed records, and NL model registrations sit in your own Typesense data volume, so you own them rather than Railway's control plane.

TYPESENSE_DATA_DIR points at the Railway volume, so restarts keep your collections.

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

[View on Railway →](https://railway.com/deploy/deploy-typesense-natural-language-search)
