# Deploy helix-foundry on Railway

Self-hosted business analytics workspace with graph-aware insights

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/helix-foundry-1)

## About

Helix Foundry is a self-hosted business analytics workspace for connecting company data, discovering relationships, and exploring metrics through a graph-aware interface. It combines an interactive web UI, a HelixDB graph backend, and a local DuckDB executor so teams can move from raw datasets to an explainable operational workspace.

Railway runs the Docker-based application and HelixDB as private services, provides a public HTTPS domain for the app, and supplies managed deployment, networking, and restart behavior.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| helix | `ghcr.io/helixdb/helixdb:v0.0.12@sha256:f22b50fdab8fadbf8b5a881e656f293fdf5c688bad018f503b8dbc2f0f29543d` | Worker |
| app | `xiaosong233/helix-foundry-railway:latest` | Web service |

## Environment variables

| Variable | Service | Default |
| --------- | ------- | ------- |
| `HELIX_DATA_DIR` | helix | /var/lib/helix |
| `HOST` | app | 0.0.0.0 |
| `PORT` | app | 3001 |
| `DATA_DIR` | app | /data |
| `EXECUTOR_URL` | app | http://127.0.0.1:3002 |
| `DUCKDB_MEMORY` | app | 512MB |
| `EXECUTOR_HOST` | app | 127.0.0.1 |
| `EXECUTOR_PORT` | app | 3002 |
| `INLINE_WORKER` | app | true |
| `ALLOW_NETWORK_ACCESS` | app | true |

## Configuration

- **Start command:** `sh -c 'node --import tsx services/executor/src/server.ts & exec node --import tsx apps/api/src/server.ts'`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/helix-foundry-1)
