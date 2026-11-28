# Deploy Infinite Canvas on Railway

Browser infinite canvas for AI image creation, editing and prompts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/infinite-canvas)

## About

[Infinite Canvas](https://github.com/basketikun/infinite-canvas) is an open-source, browser-based workspace for AI image creation: an infinite canvas with image generation, reference-image editing, a chat assistant, a prompt library and asset management.

This template runs the official `ghcr.io/basketikun/infinite-canvas:latest` image, a static front end served by nginx on port 3000. There is no database and no volume: canvases, assets and your API key are stored in your own browser. Open the public URL, then enter an OpenAI-compatible Base URL and API key in the settings at the top right.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Infinite Canvas | `ghcr.io/basketikun/infinite-canvas:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/infinite-canvas)
