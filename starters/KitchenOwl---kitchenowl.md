# Deploy KitchenOwl on Railway

Self-hosted household groceries, recipes, and shared expenses

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/kitchenowl)

## About

KitchenOwl is a self-hosted household organizer for groceries, recipes, meal plans, and shared expenses. One-click deploy creates a single service with a persistent volume — no database companion needed. After deploy, open the public URL and complete onboarding to create the owner account (username + password, no email required). Public registration stays closed after that.

Hosting KitchenOwl on Railway keeps your household's lists, recipes, and expenses on your own volume instead of a third-party cloud. The deployment is a single always-on Python service with SQLite: the wrapper maps Railway's injected `PORT` onto the app's web socket, the volume at `/data` holds the database and uploads, and the only deploy-form field is a generated session secret.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| kitchenowl | [INAPP-Mobile/kitchenowl](https://github.com/INAPP-Mobile/kitchenowl) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `JWT_SECRET_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/api/health/8M4F88S8ooi4sMbLBfkkV7ctWwgibW6V`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Starters · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/kitchenowl)
