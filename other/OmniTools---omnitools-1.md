# Deploy OmniTools on Railway

Self-hosted web toolbox for converting, editing and generating files

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/omnitools-1)

## About

[OmniTools](https://github.com/iib0011/omni-tools) is a self-hosted collection of web tools for everyday tasks: image, video, audio and PDF utilities, text and list tools, JSON, CSV and date converters, math helpers and more. Files are processed in your browser, not uploaded to the server.

This template runs the official `iib0011/omni-tools:latest` image (nginx serving a static app on port 80). It is stateless, so no volume or configuration is needed. There is no login and nothing to store, so the page is safe to leave public.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OmniTools | `iib0011/omni-tools:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/omnitools-1)
