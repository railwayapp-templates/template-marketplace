# Deploy Leafen on Railway

Notion, rebuilt as open source. Self-hosted, AGPL-3.0.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/leafen)

## About

Leafen is Notion, rebuilt as open source: pages and blocks, databases with every view, relations and formulas, comments, version history and a Notion importer, with an API and MCP so the AI agent you use can work in it too. AGPL-3.0, enterprise features included.

Leafen is one Go server with one data folder, so hosting it is one container and one volume. This template runs the official image (ghcr.io/leafen-org/leafen), keeps everything in a volume at /data, serves HTTP on port 8090 behind Railway's HTTPS, and checks /api/leafen/v1/health. On first start it makes a one-time setup code (LEAFEN_SETUP_CODE in the service's variables, also printed as a setup link in the deploy logs): open the public address, enter the code under "Other ways", and name the first administrator.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| leafen-org/leafen:latest | `ghcr.io/leafen-org/leafen:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8090 | The port Leafen serves HTTP on inside the container; Railway's proxy adds HTTPS. Keep 8090. |
| `LEAFEN_PUBLIC_URL` | - | The public https address Leafen names in links, sign-in and invitations. Filled from the Railway domain. |
| `LEAFEN_SETUP_CODE` | - | One-time code for the first administrator. LEAFEN_SETUP_LINK already carries it; or open the public address and enter this code. |
| `LEAFEN_SETUP_LINK` | - | Open this link after the deploy finishes: it carries the setup code, so you only pick your name to become the first administrator. Filled from the Railway domain and LEAFEN_SETUP_CODE. |
| `LEAFEN_MEMORY_LIMIT` | 1536m | Memory Leafen plans for, the size of your plan (for example 1536m or 2g). 1536m or more is recommended. |

## Configuration

- **Healthcheck:** `/api/leafen/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** CMS

[View on Railway →](https://railway.com/deploy/leafen)
