# Deploy Deploy EdgeEver Notes with MCP on Railway

AI-native notes app with sync and MCP, based on EdgeEver

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-edgeever-notes-with-mcp)

## About

This template deploys EdgeEver, an open-source notes workspace, as one Railway service with SQLite and a persistent volume. It is independently maintained packaging based on EdgeEver, not affiliated with or endorsed by its maintainers or Evernote.

Your notes stay in your own EdgeEver instance. Back up the volume, since it holds your data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| EdgeEver | `ghcr.io/onepush-dev/edgeever:v2.18.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `EDGE_EVER_AUTH_PASSWORD` | (secret) | Initial password for the admin account, generated per deploy; sign in as admin with it, then change it in the app |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-edgeever-notes-with-mcp)
