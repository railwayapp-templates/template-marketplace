# Deploy LanguageTool on Railway

Open-source grammar, style and spell checker server with an HTTP API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/languagetool-2)

## About

[LanguageTool](https://github.com/languagetool-org/languagetool) is a multilingual grammar, style and spell checker. This template runs its HTTP server.

This template runs the community image `erikvl87/languagetool` on port 8010. It exposes the standard API (`/v2/check`, `/v2/languages`) with no login, so anyone with the URL can use it. Point browser extensions or editors at your Railway URL as a custom server. Size the service to at least 1-2 GB of memory.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LanguageTool | `erikvl87/languagetool:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/languagetool-2)
