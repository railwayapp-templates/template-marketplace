# Deploy Vasta on Railway

Self-hosted typed notes and daily journal, a Capacities alternative

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-vasta-typed-notes)

## About

This template runs Vasta, an open-source, self-hosted typed notes and daily journal app, as one Railway service with SQLite on a single volume. A notebook icon is used for this listing.

This template runs one container from the Vasta 0.8.0 image with a single volume at /data that holds the SQLite database and any uploaded media, so your notes stay on infrastructure you control rather than in a vendor's cloud.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| vasta | `ghcr.io/onepush-dev/vasta:0.8.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `VASTA_WEB_URL` | - | Public HTTPS address of Vasta, used in links from reminders and bots |
| `VASTA_ADMIN_PASSWORD` | (secret) | Generated password for the first owner account admin, set on first boot only |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-vasta-typed-notes)
