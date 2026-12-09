# Deploy Statecraft on Railway

Multiplayer UI design canvas running real React and Vue components.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/statecraft)

## About

Statecraft is an open-source multiplayer UI design canvas that renders real React and Vue components from a codebase, connects to coding agents via MCP, and previews pull requests.

This template provisions a complete two-origin Statecraft team server on Railway with zero DNS setup required:

1. **`statecraft`** (`ghcr.io/statecraftapp/statecraft:latest`) runs the editor SPA, the open-source Convex SQLite backend, the folder-import relay, and the background agent worker, backed by a persistent `/data` volume.
2. **`canvas`** (`caddy:2-alpine`) provides a second public `*.up.railway.app` HTTPS origin for cross-origin component sandboxing and unauthenticated `/p/...` Play share links, forwarding over Railway IPv6 private networking.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| canvas | `caddy:2-alpine` | Web service |
| statecraft | `ghcr.io/statecraftapp/statecraft:latest` | Web service |

## Configuration

- **Start command:** `sh -c "exec caddy reverse-proxy --from :${PORT:-8080} --to ${STATECRAFT_UPSTREAM:-http://statecraft.railway.internal:8080}"`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/statecraft)
