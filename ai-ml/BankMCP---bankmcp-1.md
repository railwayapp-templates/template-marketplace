# Deploy BankMCP on Railway

Read-only MCP server that lets your AI read your own bank accounts

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bankmcp-1)

## About

[BankMCP](https://github.com/noskillish/bankmcp) is a self-hosted, read-only MCP server that gives AI assistants access to your own bank accounts through open banking (Enable Banking).

This template runs the official `ghcr.io/noskillish/bankmcp:latest` image with a persistent volume at `/data` that holds settings and OAuth tokens. A random `ADMIN_PASSWORD` is generated into the service variables: read it in the Variables tab in Railway. `BASE_URL` is set to the public Railway domain. Open the URL, sign in with that password and enter your Enable Banking application id and private key in the setup page. Then add `https:///mcp` as a remote MCP server in your AI client.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| BankMCP | `ghcr.io/noskillish/bankmcp:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `ADMIN_PASSWORD` | (secret) |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/bankmcp-1)
