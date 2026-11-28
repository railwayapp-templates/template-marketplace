# Deploy Restock Watch on Railway

Discord alerts for new and restocked products on store pages you choose

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/restock-watch)

## About

Restock Watch watches online store pages you choose and posts to a Discord channel when a new product appears or a sold-out product is back in stock. It reads Shopify, Lightspeed, CrystalCommerce and Ecwid stores natively, plus any product page with schema.org data, and needs no code changes: you paste URLs into a variable.

Restock Watch is a single small Python worker. Every few minutes it reads the pages listed in `WATCH_URLS`, compares each product with what it saw before, and sends Discord alerts for new products and restocks. What it has seen is kept in a SQLite file on a Railway volume, so redeploys never re-announce old products. The first read of a new page is silent: its products are recorded, then only changes are announced. It runs on Railway's Hobby plan, needs no database service and no public domain, and is configured entirely through service variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| restock-watch | [oliviertalane/restock-watch](https://github.com/oliviertalane/restock-watch) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for the daily status report, e.g. America/Toronto. |
| `WATCH_URLS` | - | Pages to watch, one per line (collection, category, search or product pages). Optional [Section] lines and | include= / exclude= filters: see the overview. |
| `HEARTBEAT_HOUR` | 9 | Hour (0-23, in TZ) of the daily status report listing failing pages; off to disable. |
| `DISCORD_MENTION` | - | Optional text put in front of every alert, e.g. @everyone or <@&ROLE_ID>. |
| `EXCLUDE_KEYWORDS` | - | Optional comma-separated terms: a product whose title matches one is not announced (applies to every URL). |
| `INCLUDE_KEYWORDS` | - | Optional comma-separated terms: only products whose title matches one are announced (applies to every URL). Empty announces everything. |
| `DISCORD_WEBHOOK_URL` | - | Discord webhook that receives the alerts: Channel settings > Integrations > Webhooks > New Webhook > Copy Webhook URL. |
| `SCAN_INTERVAL_MINUTES` | 10 | Minutes between scans (minimum 5). |

## Configuration

- **Volume:** `/data`

**Category:** Automation · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/restock-watch)
