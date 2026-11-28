# Deploy Oxynote on Railway

Docs with live Prometheus and SQL charts, reviewed like PRs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-oxynote-live-docs-wiki)

## About

This template deploys one Oxynote service with embedded PostgreSQL and a persistent volume, so live charts sit beside the text that explains them. This is an independent onepush-dev packaging template, not an endorsed or official upstream listing.

This template runs one Oxynote service built from the onepush-dev packaging of the pinned upstream 0.9.3 image, with PostgreSQL 18 embedded in the same container and a persistent volume at /oxynote/data.

Railway handles the HTTPS domain, restarts and the volume. ADMIN_PASSWORD is read only on first boot, so changing it later does not reset the existing admin account password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Oxynote | `ghcr.io/onepush-dev/oxynote:0.9.3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ADMIN_PASSWORD` | (secret) | Password for the first admin (admin@example.com); generated per deploy, read only on first boot |
| `OXYNOTE_PUBLIC_URL` | - | Public HTTPS origin of the app; cookies, CORS and MCP derive from it |

## Configuration

- **Healthcheck:** `/login`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/oxynote/data`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/deploy-oxynote-live-docs-wiki)
