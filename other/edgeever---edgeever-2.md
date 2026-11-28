# Deploy edgeever on Railway

AI-native note-taking app & Evernote/Obsidian alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/edgeever-2)

## About

EdgeEver is an open-source, AI-native notes and knowledge workspace for capturing, organizing, editing, and syncing information across devices. It combines a fast three-pane web experience with rich notes, tables, diagrams, posters, web clipping, public sharing, and native MCP support, while keeping data self-hosted in SQLite and local storage.

Railway runs the official EdgeEver GHCR image with managed HTTPS networking and persistent volumes. The service exposes its web UI and API on port 8787.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| edgeever | `ghcr.io/tianma-if/edgeever:v2.31.0` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `PORT` | 8787 |
| `EDGE_EVER_AUTH_PASSWORD` | (secret) |
| `EDGE_EVER_AUTH_USERNAME` | (secret) |
| `EDGE_EVER_CONTAINER_IMAGE` | ghcr.io/tianma-if/edgeever |
| `EDGE_EVER_SESSION_TTL_DAYS` | 400 |
| `EDGE_EVER_IDLE_TIMEOUT_SECONDS` | 120 |
| `EDGE_EVER_CREDENTIALS_ENCRYPTION_KEY` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/edgeever-2)
