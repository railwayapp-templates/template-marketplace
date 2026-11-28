# Deploy EdgeEver on Railway

AI-native self-hosted notes with sync, Markdown editor and MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/edgeever-1)

## About

[EdgeEver](https://github.com/tianma-if/edgeever) is a self-hosted knowledge base and note-taking app with a Markdown/WYSIWYG editor, sync across devices and a built-in MCP endpoint.

This template runs the official `ghcr.io/tianma-if/edgeever:latest` image with a persistent volume at `/data` holding the SQLite database and attachments. Sign in as `admin` with the generated password stored in the `EDGE_EVER_AUTH_PASSWORD` variable of the service (Railway Variables tab).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| EdgeEver | `ghcr.io/tianma-if/edgeever:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `EDGE_EVER_AUTH_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/edgeever-1)
