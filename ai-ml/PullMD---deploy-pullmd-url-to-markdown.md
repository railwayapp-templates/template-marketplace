# Deploy PullMD on Railway

Turn web pages, PDFs and docs into clean Markdown for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-pullmd-url-to-markdown)

## About

This template deploys PullMD, an AGPL-3.0 self-hosted converter that turns web pages and documents into clean Markdown for people and AI agents.

PullMD is an AGPL-3.0 converter that turns web pages, PDFs and Office files into clean Markdown for people and AI agents.

Your data stays in your Railway project, with conversion history and the SQLite cache on the /data volume of the pullmd service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| markitdown | `aeternalabshq/pullmd-markitdown:3.21.0` | Worker |
| pullmd | `ghcr.io/onepush-dev/pullmd:3.21.0` | Web service |
| playwright | `aeternalabshq/pullmd-playwright:3.21.0` | Worker |
| trafilatura | `aeternalabshq/pullmd-trafilatura:3.21.0` | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PUBLIC_URL` | - | Public HTTPS URL of this instance, used for share links, login checks and MCP; follows the Railway domain |
| `MARKITDOWN_URL` | - | Private URL of the MarkItDown sidecar for PDFs, Office files and YouTube transcripts |
| `PLAYWRIGHT_URL` | - | Private URL of the headless-browser (Playwright) sidecar for JavaScript-heavy pages |
| `TRAFILATURA_URL` | - | Private URL of the trafilatura extraction sidecar |
| `OAUTH_JWT_SECRET` | (secret) | Generated signing secret that enables OAuth 2.1 login for MCP clients such as claude.ai and Claude Desktop |
| `PULLMD_ADMIN_PASSWORD` | (secret) | Generated password for the admin account admin@pullmd.local, used on first boot; change it in the app afterwards |

## Configuration

- **Healthcheck:** `/api/status`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-pullmd-url-to-markdown)
