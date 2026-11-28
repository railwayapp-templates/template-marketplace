# Deploy VERT on Railway

Open-source file converter that runs locally in the browser

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vert-1)

## About

[VERT](https://github.com/VERT-sh/VERT) is an open-source file converter for images, audio, documents and more. Conversions run locally in the browser with WebAssembly, so files stay on the visitor's device.

This template runs the official `ghcr.io/vert-sh/vert:latest` image, a static site served by nginx on port 80. There is no account or setup: open the URL and drop in a file. Video conversion is handed to VERT's public `vertd` server by default; everything else runs in the browser.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| VERT | `ghcr.io/vert-sh/vert:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/vert-1)
