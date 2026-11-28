# Deploy Typesense 30.2 Search Engine on Railway

Typo-tolerant search API with a password-protected web dashboard.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/typesense-302-search-engine)

## About

Typesense is an open-source, typo-tolerant search engine with a simple REST API: instant full-text search, filters, facets, geo search, vector and hybrid search, and conversational (RAG) search. This template runs the official Typesense server on a Railway volume with a generated admin key, plus a password-protected web dashboard.

Typesense keeps its indexes in memory and persists data on disk, so hosting it needs a persistent volume, an admin API key, enough RAM for your data and a stable restart path. This community template builds the official `typesense/typesense` image (pinned by digest) with a start script that listens dual-stack, sizes thread pools from the service's CPU limit instead of the host's 96 cores, lets the single-node Raft state survive the new IP of every redeploy, and never fails a deploy on a bad variable. A second service serves the open-source Typesense Dashboard behind a Caddy login and proxies its API calls to Typesense over the private network.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Typesense | [baranberkay96/typesense-railway](https://github.com/baranberkay96/typesense-railway) (branch: main) (root: /services/typesense) | Web service |
| Typesense Dashboard | [baranberkay96/typesense-railway](https://github.com/baranberkay96/typesense-railway) (branch: main) (root: /services/dashboard) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Typesense | 8108 | Port Typesense listens on; the public domain and healthcheck use it. |
| `TYPESENSE_URL` | Typesense | - | URL for other Railway services: reference ${{Typesense.TYPESENSE_URL}}. |
| `TYPESENSE_API_KEY` | Typesense | (secret) | Admin API key (16+ characters). Backend only; create search-only keys for browsers. |
| `TYPESENSE_PUBLIC_URL` | Typesense | - | Public HTTPS URL for browser search with a search-only key. |
| `TYPESENSE_ENABLE_CORS` | Typesense | true | Allow browser requests from other origins (needed for frontend search). |
| `TYPESENSE_CORS_DOMAINS` | Typesense | - | Optional comma-separated origins allowed by CORS (empty = all). |
| `TYPESENSE_THREAD_POOL_SIZE` | Typesense | - | Request threads. Empty = 8 per CPU of this service (16-128). |
| `TYPESENSE_SNAPSHOT_INTERVAL_SECONDS` | Typesense | 3600 | Seconds between on-disk Raft snapshots (faster restarts). |
| `PORT` | Typesense Dashboard | 8080 | Port the dashboard listens on. |
| `TYPESENSE_HOST` | Typesense Dashboard | - | Typesense host on the private network. |
| `TYPESENSE_PORT` | Typesense Dashboard | - | Typesense port. |
| `TYPESENSE_API_KEY` | Typesense Dashboard | (secret) | Key the dashboard logs in with (given to the browser only after the login). |
| `DASHBOARD_PASSWORD` | Typesense Dashboard | (secret) | Dashboard login password (12-72 characters). |
| `DASHBOARD_USERNAME` | Typesense Dashboard | (secret) | Dashboard login name. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Healthcheck:** `/healthz`

**Category:** Other · **Tags:** typesense, search, search-engine, full-text-search, vector-search · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/typesense-302-search-engine)
