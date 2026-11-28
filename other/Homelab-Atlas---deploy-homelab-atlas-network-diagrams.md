# Deploy Homelab Atlas on Railway

Local-first visual editor for clear homelab network diagrams

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-homelab-atlas-network-diagrams)

## About

This template deploys the unmodified upstream Homelab Atlas 0.12.0 image as one stateless Railway service for drawing servers, services, and network gear.

Homelab Atlas is an MIT licensed diagram editor you can run on Railway as one service. This is independent community packaging of the unmodified upstream image, not affiliated with or endorsed by the project. Diagrams are saved in each browser, not on the server, so keep a JSON backup. Upstream describes the project as an early version.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| homelab-atlas | `ghcr.io/aiden0rchad/homelab-atlas:0.12.0@sha256:c20175242be8e4a7c2a06f175c506c4b3eaa88c2a60ffbc9d4eebcec60cd1987` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ATLAS_API_TOKEN` | (secret) | Bearer token (48 characters) protecting the discovery API; generated per deploy. |
| `ATLAS_ALLOWED_HOSTS` | - | Hostnames the discovery API accepts; set to the service's public Railway domain. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-homelab-atlas-network-diagrams)
