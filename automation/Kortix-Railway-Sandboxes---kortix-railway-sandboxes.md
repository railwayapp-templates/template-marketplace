# Deploy Kortix (Railway Sandboxes) on Railway

Self-host Kortix AI agents with Railway Sandboxes and persistent workspaces

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kortix-railway-sandboxes)

## About

Run Kortix 0.18.15 with Railway Sandboxes and persistent workspaces. This community preview uses a compatibility adapter instead of a Platinum account.

One Railway service manages a dedicated controller sandbox and separate agent sandboxes. The controller runs the Kortix web app, API, database and storage services.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Kortix | `ghcr.io/hmseeb/kortix-railway-template:0.18.15-r1` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | - |
| `ADMIN_EMAIL` | - | Email address for your Kortix administrator. |
| `ADAPTER_SECRET` | (secret) | - |
| `ADMIN_PASSWORD` | (secret) | Initial Kortix administrator password. Change after sign-in. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/kortix-railway-sandboxes)
