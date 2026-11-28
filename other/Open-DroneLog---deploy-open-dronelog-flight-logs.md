# Deploy Open DroneLog on Railway

Self-hosted drone flight-log analyzer, maps and logbook

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-open-dronelog-flight-logs)

## About

This template deploys Open DroneLog, a self-hosted drone flight-log analyzer and logbook, as independent community packaging of arpanghosh8453/open-dronelog 3.3.2 (AGPL-3.0, Copyright 2026 Arpan Ghosh). It is not affiliated with or endorsed by Open DroneLog, DJI, Litchi, Airdata, or DroneDeploy.

Open DroneLog is AGPL-3.0 open-source software, and this template runs an unmodified upstream image, so your flight logs sit in a DuckDB database on a volume in your own Railway service.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-dronelog | `ghcr.io/onepush-dev/open-dronelog:3.3.2` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PROFILE_CREATION_PASS` | - | Generated master password required to create or delete extra profiles |
| `DEFAULT_PROFILE_PASSWORD` | (secret) | Generated password that locks the default profile, applied on first boot only; use it to unlock the app |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data/drone-logbook`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-open-dronelog-flight-logs)
