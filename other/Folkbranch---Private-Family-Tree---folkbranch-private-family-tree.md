# Deploy Folkbranch - Private Family Tree on Railway

Self-hosted family tree, genealogy software and private family archive.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/folkbranch-private-family-tree)

## About

Folkbranch is self-hosted genealogy software for creating a private family tree and preserving family history. Build your family tree online, organise family photos and stories, explore places and events, and invite relatives to contribute to your own family archive.

The template runs Folkbranch as one service and creates a persistent volume mounted at `/data` for the archive and uploaded files. Your data stays in your Railway project. Railway charges for service resources and storage; see [Railway pricing](https://railway.com/pricing). Keep an independent backup: deleting the volume deletes its contents.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| folkbranch | `ghcr.io/danarkhipov/folkbranch:latest` | Web service |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/folkbranch-private-family-tree)
