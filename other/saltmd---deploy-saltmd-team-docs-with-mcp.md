# Deploy salt.md on Railway

Team docs and databases your AI agents can edit over MCP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-saltmd-team-docs-with-mcp)

## About

This template deploys salt.md, a self-hosted docs and databases workspace, as one Railway service with a persistent volume that people and MCP clients can edit.

This template runs the unmodified upstream salt.md 1.1.7 binary from the official image, with a start script that creates the owner account before the public port opens.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| salt | `ghcr.io/onepush-dev/salt-md:1.1.7` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SALT_ADMIN_PASSWORD` | (secret) | Password for the owner account (admin@example.com), generated per deploy and used once on first start to create it before the public port opens. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-saltmd-team-docs-with-mcp)
