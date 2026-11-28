# Deploy Deploy Doca Collaborative Docs on Railway

Self-hosted co-editing docs, sheets, slides and knowledge base

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-doca-collaborative-docs)

## About

This template deploys Doca, an open-source collaborative document workspace, as one container with SQLite and local files on a persistent volume.

Doca is MIT-licensed open-source software for documents, sheets, slides, canvas and a knowledge base, with real-time co-editing. This is an independent Railway packaging template, not an official or endorsed listing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Doca | `ghcr.io/onepush-dev/doca:0.2.32` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DOCA_ORIGIN` | - | Public HTTPS address of Doca; requests for any other host are rejected |
| `DOCA_ADMIN_PASSWORD` | (secret) | Password for the first administrator (login: admin), created on first boot |
| `DOCA_CREDENTIAL_MASTER_KEY` | (secret) | 64-hex master key that encrypts stored credentials; keep it forever |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-doca-collaborative-docs)
