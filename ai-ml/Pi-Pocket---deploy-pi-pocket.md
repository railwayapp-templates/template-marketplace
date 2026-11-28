# Deploy Pi Pocket on Railway

Durable, multiplayer mobile web app for Pi coding agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-pi-pocket)

## About

Pi Pocket is a durable, multiplayer, mobile-first web app for Pi coding agents, packaged here as a single Railway service with one persistent volume.

This template runs the unmodified upstream Pi Pocket v0.29.0-beta.8 image as one Railway service, with a public HTTPS domain on port 8080 and a single volume mounted at /data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pi-pocket | `ghcr.io/onepush-dev/pi-pocket:0.29.0-beta.8` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PI_POCKET_OWNER_TOKEN` | (secret) | Owner sign-in token, generated per deploy. Open /login?token=PI_POCKET_OWNER_TOKEN on the Railway domain once per browser. Seeded on first boot only; rotate it in the app. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deploy-pi-pocket)
