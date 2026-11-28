# Deploy ragnarok-remote-client on Railway

Serve Ragnarok Online assets from GRF files over HTTP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ragnarok-remote-client)

## About

Ragnarok Remote Client is a lightweight HTTP server for Ragnarok Online game resources, built with Swift and Vapor. It serves background music and extracts files from GRF archives on demand.

This template deploys a prebuilt Docker image containing game resources. No file uploads, database, or persistent volume are required.

The server listens on port 8080. After deployment, generate a public domain targeting that port and append `/client` to obtain your resource base URL:

`https://your-service.up.railway.app/client`

For example, request background music at:

`https://your-service.up.railway.app/client/BGM/01.mp3`

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| arkadeleon/ragnarok-remote-client | `arkadeleon/ragnarok-remote-client` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Storage

[View on Railway →](https://railway.com/deploy/ragnarok-remote-client)
