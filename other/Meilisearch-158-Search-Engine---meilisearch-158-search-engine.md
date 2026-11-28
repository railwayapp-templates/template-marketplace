# Deploy Meilisearch 1.58 Search Engine on Railway

Typo-tolerant full-text, vector and hybrid search API with a master key.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/meilisearch-158-search-engine)

## About

Meilisearch is an open-source search engine with a simple REST API: typo-tolerant full-text search, filters, facets, geo search and vector or hybrid (AI) search, with answers in milliseconds. This template runs the official Meilisearch Community Edition on a Railway volume, secured with a generated master key.

Meilisearch stores its indexes in an on-disk LMDB database, so hosting it needs a persistent volume, a master key that protects every route in production mode, and enough RAM for indexing. This community template builds the official `getmeili/meilisearch` image (pinned by digest) with a small start script, mounts a Railway volume at `/meili_data`, generates a 40-character master key and listens dual-stack so other Railway services reach it on the private network while browsers use the public HTTPS domain. Bad values in the deploy form never crash the service: they fall back to safe defaults, and a missing or short master key locks the API instead of opening it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Meilisearch | [baranberkay96/meilisearch-railway](https://github.com/baranberkay96/meilisearch-railway) (branch: main) (root: /services/meilisearch) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7700 | Port Meilisearch listens on; the public domain and healthcheck use it. |
| `MEILI_ENV` | production | production (default) or development (adds the built-in web dashboard; the key is still required). |
| `MEILI_LOG_LEVEL` | INFO | ERROR, WARN, INFO, DEBUG or TRACE. |
| `MEILI_MASTER_KEY` | - | Master key (16+ characters). Use it to create scoped API keys; never ship it to browsers. |
| `MEILI_UPGRADE_DB` | true | true lets a newer Meilisearch upgrade the database in place (dumpless upgrade). |
| `MEILI_NO_ANALYTICS` | true | true turns off Meilisearch's anonymous telemetry. |
| `MEILISEARCH_PUBLIC_URL` | - | Public HTTPS URL (API; browser search with a search-only key). |
| `MEILISEARCH_PRIVATE_URL` | - | URL for other Railway services: reference ${{Meilisearch.MEILISEARCH_PRIVATE_URL}}. |
| `MEILI_SCHEDULE_SNAPSHOT` | - | Seconds between snapshots into /meili_data/snapshots (e.g. 86400). Empty = off. |
| `MEILI_HTTP_PAYLOAD_SIZE_LIMIT` | 100MB | Largest accepted request body (document batches). |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/meili_data`

**Category:** Other · **Tags:** meilisearch, search, search-engine, full-text-search, vector-search · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/meilisearch-158-search-engine)
