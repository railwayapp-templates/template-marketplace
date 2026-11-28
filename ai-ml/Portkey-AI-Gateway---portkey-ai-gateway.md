# Deploy Portkey AI Gateway on Railway

Fast open-source gateway routing requests to 250+ LLMs with one API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/portkey-ai-gateway)

## About

[Portkey AI Gateway](https://github.com/Portkey-AI/gateway) is a small, fast AI gateway that gives one OpenAI-compatible API in front of many LLM providers, with fallbacks, retries and load balancing.

This template runs the official `portkeyai/gateway:latest` image. The gateway stores no secrets: provider API keys are sent by your clients with each request (or via Portkey headers), so nothing needs to be configured at deploy time. Open the public URL for the gateway page and point your OpenAI-compatible client at `https:///v1`.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Portkey AI Gateway | `portkeyai/gateway:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/portkey-ai-gateway)
