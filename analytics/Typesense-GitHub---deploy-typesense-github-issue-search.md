# Deploy Typesense GitHub on Railway

Search GitHub issues, PRs and repo docs in one index

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-typesense-github-issue-search)

## About

One Typesense index for a repo's GitHub issues, pull requests and markdown docs, so one search box replaces three tabs. Ships Typesense 30 behind a Caddy proxy on Railway's PORT; for maintainers who want embeddable issue search.

The index lives on your Railway volume, not someone else's cluster. This template runs Typesense 30 behind a Caddy proxy on Railway's PORT that forwards to 8118, so both the public HTTPS domain and the private URL reach the engine. Replace TYPESENSE_API_KEY right after deploy and issue search-only keys from /keys.

Your GitHub token and the synced issues, pull requests and doc sections stay under your control; Railway handles TLS, the volume and restarts.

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

[View on Railway →](https://railway.com/deploy/deploy-typesense-github-issue-search)
