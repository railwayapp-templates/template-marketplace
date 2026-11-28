# Deploy 3D Asset Server on Railway

Search free HDRIs, textures and 3D models across 20 sources

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/3d-asset-server)

## About

[3D Asset Server](https://github.com/arielshad/3d-asset-server) searches free 3D assets (HDRIs, textures, models) across about 20 sources and exposes a web UI, a REST API and an MCP endpoint.

This template runs the official `ghcr.io/arielshad/3d-asset-server` image. Access is protected by an API key that is generated for you: read `ASSET_SERVER_API_KEY` in the service Variables tab; the web UI asks for it once, and API or MCP clients send it as `Authorization: Bearer `. The service is stateless.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| 3D Asset Server | `ghcr.io/arielshad/3d-asset-server:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ASSET_SERVER_API_KEY` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/3d-asset-server)
