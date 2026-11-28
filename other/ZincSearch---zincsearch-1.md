# Deploy ZincSearch on Railway

Lightweight search engine with a web UI and an Elasticsearch-style API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zincsearch-1)

## About

[ZincSearch](https://github.com/zincsearch/zincsearch) is a lightweight search engine written in Go: it indexes JSON documents and offers a web UI plus an Elasticsearch-compatible API for ingesting and searching them.

This template runs the official `public.ecr.aws/zinclabs/zincsearch:0.4.10` image on port 4080 with a persistent volume at `/data` for indexes. The first admin account is created from the service variables `ZINC_FIRST_ADMIN_USER` and `ZINC_FIRST_ADMIN_PASSWORD`; both are generated at deploy time. Open the service Variables tab to read them, then sign in at the public URL.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ZincSearch | `public.ecr.aws/zinclabs/zincsearch:0.4.10` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ZINC_FIRST_ADMIN_USER` | (secret) |
| `ZINC_FIRST_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/zincsearch-1)
