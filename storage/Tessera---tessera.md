# Deploy Tessera on Railway

Self-hosted file sharing with expiring links, passwords, and previews.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tessera)

## About

Deploy Tessera from the published container image `ghcr.io/limatura/tessera:latest` and host a private file-sharing service on Railway. The template includes the service variables and a persistent volume mounted at `/data`.

Railway runs Tessera as a single image-based service. The included 500 MB volume stores the SQLite database, encryption key, logs, and local uploads. Increase the volume size or configure an external storage backend as your instance grows.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tessera | `ghcr.io/limatura/tessera:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/tessera)
