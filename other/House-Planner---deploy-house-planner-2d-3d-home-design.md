# Deploy House Planner on Railway

Self-hosted 2D and 3D house plans, utilities and materials

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-house-planner-2d-3d-home-design)

## About

This template deploys House Planner, an open-source house planner, as one self-hosted Railway service with a 2D plan editor, 3D preview, map overlay, utility layers and a bill of materials.

On Railway, the plan, saved versions, named snapshots and config file live on a volume mounted at /var/lib/house-planner, so the data stays with your deployment.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| house-planner | `ghcr.io/onepush-dev/house-planner:5c91280-r1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOUSE_PASSWORD` | (secret) | Editor login password, applied on first install (generated, 24 chars). Copy it from Variables to log in |
| `HOUSE_SETUP_KEY` | - | Secret key that guards the installer/setup endpoint so strangers can't re-run setup (generated, 32 chars) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/house-planner`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-house-planner-2d-3d-home-design)
