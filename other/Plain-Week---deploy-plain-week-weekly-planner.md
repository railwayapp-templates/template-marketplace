# Deploy Plain Week on Railway

Minimal offline-first weekly planner PWA with recurring tasks

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-plain-week-weekly-planner)

## About

Plain Week is a minimal, offline-first weekly planner with recurring tasks, and this Railway template runs it as a single container with SQLite on a volume. Independent community packaging of the unmodified upstream image, not affiliated with or endorsed by the Plain Week project.

This template runs the unmodified upstream Plain Week 0.3.15 image, a minimal offline-first weekly planner, as one Railway service with SQLite on a volume at /app/storage.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| plain-week | `ghcr.io/onepush-dev/plain-week:0.3.15-r1` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `APP_KEY` | Laravel encryption key (32 characters); generated per deploy. Do not change after first use or sessions and encrypted data break. |
| `APP_URL` | Public https address of the app (the Railway domain); used for links and the PWA. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-plain-week-weekly-planner)
