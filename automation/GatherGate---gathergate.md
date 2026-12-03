# Deploy GatherGate on Railway

Self-hosted alternative to Content Snare & FileInvite (MIT, MCP 2.0).

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gathergate)

## About

GatherGate is a self-hosted, MIT-licenced alternative to Content Snare and FileInvite. It provides magic-link client document checklists, deterministic file and form validation, AES-256-GCM encryption at rest, and a metadata-only MCP 2.0 server—all packaged in a single lightweight container with zero external database dependencies. Visit https://gathergate.app or https://github.com/FAAS19/gathergate for documentation and source code.

This template deploys `ghcr.io/faas19/gathergate:latest` with HTTP networking on port `3080` and a `/healthz` healthcheck endpoint. Application state—including the SQLite WAL database and AES-256-GCM encrypted file blobs—is stored on a persistent Railway volume mounted at `/data`. On first deploy, Railway auto-generates a 64-character hex `MASTER_KEY` secret; back this key up offline, as encrypted blobs cannot be decrypted without it. `BASE_URL` is automatically derived from `RAILWAY_PUBLIC_DOMAIN`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GatherGate | `ghcr.io/faas19/gathergate:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOST` | 0.0.0.0 | Bind address for the GatherGate HTTP server (keep 0.0.0.0 for Railway) |
| `PORT` | 3080 | HTTP listening port matching Railway networking configuration (3080) |
| `DATA_DIR` | /data | Directory path for SQLite WAL database and encrypted file blobs (/data volume) |
| `NODE_ENV` | production | Node.js runtime environment mode (production) |
| `MASTER_KEY` | - | 64-character hex AES-256-GCM encryption key; back this up offline |
| `TRUST_PROXY` | true | Trust X-Forwarded-* headers from Railway reverse proxy (true) |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/gathergate)
