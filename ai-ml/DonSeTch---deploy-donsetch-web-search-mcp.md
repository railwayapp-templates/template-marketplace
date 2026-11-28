# Deploy DonSeTch on Railway

Keyless web search, fetch and crawl MCP server for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-donsetch-web-search-mcp)

## About

This template deploys DonSeTch, an independent community packaging of the AGPL-3.0 web access MCP server, as one always-on service behind a bearer-token URL.

This template runs the unmodified DonSeTch v5.5.4 Linux release binary, checked against its published SHA256, inside a single donsetch service started in HTTP mode on port 8080.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| donsetch | `ghcr.io/onepush-dev/donsetch:5.5.4` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `DONSETCH_HTTP_TOKEN` | (secret) | Generated bearer token MCP clients must send to /mcp (Authorization: Bearer) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-donsetch-web-search-mcp)
