# Deploy NiubiGEO on Railway

Open-source AI brand visibility and competitor reports (GEO)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-niubigeo-ai-visibility-reports)

## About

This template deploys NiubiGEO, an open-source tool showing how AI models describe your brand, which competitors they name and which sources they cite.

This template runs one NiubiGEO container built from the community-maintained onepush-dev/niubigeo:0.3.3 image, which wraps the upstream v0.3.3 release (Apache-2.0) with a login gate and a schedule worker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| NiubiGEO | `ghcr.io/onepush-dev/niubigeo:0.3.3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `NIUBIGEO_PASSWORD` | (secret) | Generated login password for the workbench (user admin); the app has no built-in auth, so the bundled login gate uses this. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-niubigeo-ai-visibility-reports)
