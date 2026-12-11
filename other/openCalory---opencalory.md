# Deploy openCalory on Railway

Self-hosted offline-first calorie and macro tracker PWA with sync

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencalory)

## About

openCalory is a free, open source, offline-first calorie, macro and micronutrient tracker built as a Progressive Web App. It ships a built-in catalog of more than 130,000 foods, scans barcodes, estimates adaptive TDEE from your weight trend and can scan meal photos and nutrition labels with any OpenAI-compatible vision model.

This template runs the official `ghcr.io/nathanp278/opencalory` image (Next.js standalone) as a single service. Your diary lives in each browser's IndexedDB first, and the server keeps a central SQLite database on a Railway volume at `/app/data`, so phones, tablets and desktops stay in sync and the data survives redeploys. No external database is needed.

Sync and AI routes are locked with a generated passphrase (`SYNC_ACCESS_KEY`). Copy it from the service's Variables tab and enter it once per device under Settings to unlock sync. Over HTTPS on the Railway domain you can install the app to your home screen and use the camera barcode scanner.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openCalory | `ghcr.io/nathanp278/opencalory:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | HTTP port the openCalory server listens on inside the container. |
| `AI_MODEL` | - | Optional vision model ID on the AI_BASE_URL provider, used for meal photo and nutrition label scanning. |
| `AI_API_KEY` | (secret) | Optional API key for the AI_BASE_URL provider. Used for meal photo and nutrition label scanning. |
| `AI_BASE_URL` | - | Optional OpenAI-compatible base URL, for example https://openrouter.ai/api/v1. Leave empty to disable AI scanning. |
| `USDA_API_KEY` | (secret) | Optional USDA FoodData Central API key. The DEMO_KEY is used when empty. |
| `SYNC_ACCESS_KEY` | - | Passphrase that unlocks sync and AI routes on each device. Enter it once per device under Settings. |
| `SHORTCUT_API_KEY` | (secret) | Bearer token that authenticates the Apple Health iOS Shortcut endpoints. |
| `TURSO_AUTH_TOKEN` | (secret) | Auth token for a remote Turso database. Leave empty when using the local SQLite file. |
| `TURSO_DATABASE_URL` | file:/app/data/opencalory.db | Central sync database URL. Defaults to a SQLite file on the volume at /app/data. Set a libsql:// Turso URL to use a remote Turso database instead. |
| `OPENCALORY_PUBLIC_ORIGIN` | - | Public origin used for origin checks and secure cookies. Follows the Railway public domain. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/opencalory)
