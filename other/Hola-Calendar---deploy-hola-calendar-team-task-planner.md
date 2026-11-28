# Deploy Hola-Calendar on Railway

Lightweight self-hosted task and project workbench for teams

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-hola-calendar-team-task-planner)

## About

This template deploys Hola-Calendar, a self-hosted task and project workbench, as independent community packaging of Ray-hola/Hola-Calendar at commit 829d578 (MIT). It is not affiliated with or endorsed by Hola-Calendar.

Hola-Calendar is an MIT-licensed task and project workbench, and this template runs it as a single Railway service built from commit 829d578 of the upstream repository.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hola-calendar | `ghcr.io/onepush-dev/hola-calendar:829d578` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOLA_ADMIN_PASSWORD` | (secret) | Generated password for the superadmin account, applied once on first boot; change it in the app afterwards |
| `WORK_CALENDAR_ORIGINS` | - | Browser origin(s) the server accepts for requests; follows the Railway domain. Add a custom domain here (comma-separated) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-hola-calendar-team-task-planner)
