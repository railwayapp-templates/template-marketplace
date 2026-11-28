# Deploy PancakeSlicer on Railway

Self-hosted non-planar 3D-printer slicer with a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-pancakeslicer-3d-slicer)

## About

This template deploys PancakeSlicer, an independently packaged, self-hosted browser slicer for non-planar 3D printing, built on the OrcaSlicer engine.

This template runs the unmodified PancakeSlicer 0.5.0 image as a single service called pancakeslicer, with a public domain on port 8080 and a volume mounted at /data.

This is independent community packaging of ZimengXiong/PancakeSlicer v0.5.0. It is not affiliated with or endorsed by PancakeSlicer or OrcaSlicer.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pancakeslicer | `ghcr.io/onepush-dev/pancakeslicer:0.5.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ORCA_WEB_BEARER_TOKEN` | (secret) | Generated access token; paste it when the web UI asks, required for uploads, slicing and settings changes |

## Configuration

- **Healthcheck:** `/api/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-pancakeslicer-3d-slicer)
