# Deploy Process Engineering Suite (PlantCraft-based) on Railway

Open platform for process engineers: signals, Desk, notebooks, AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-process-engineering-suite)

## About

This template deploys the central platform of Process Engineering Suite (based on PlantCraft) on Railway.

This template runs the central platform service of Process Engineering Suite (based on PlantCraft) in your own Railway project.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| plantcraft | `ghcr.io/onepush-dev/plantcraft:0.6.1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PLANTCRAFT_ADMIN_PASSWORD` | (secret) | Generated password for the built-in administrator (username: admin); written to the password file PlantCraft reads at start. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/deploy-process-engineering-suite)
