# Deploy Karakeep on Railway

Bookmark manager with AI tagging and full-page archive. Was Hoarder.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/karakeep-2)

## About

# Karakeep

[Karakeep](https://karakeep.com/) (previously Hoarder) is a self-hostable bookmark-everything app: save links, notes, and images, and let AI tag them automatically. Full-text search, full-page archival, screenshots, browser extensions, and mobile apps included.

> **Plan requirement:** The `web` service uses about 0.6 GB of RAM at idle, so this needs the Trial, Hobby or a higher plan. On the Free plan (0.5 GB per service) it gets killed for running out of memory.

## What this template deploys

| Service | Purpose |
|---|---|
| `web` | The Karakeep app (public, with a persistent volume for your data) |
| `chrome` | Headless browser used to crawl, screenshot, and archive the pages you bookmark (private) |
| `meilisearch` | Full-text search engine (private, with a persistent volume) |

Secrets are generated automatically on deploy. No configuration is required: click deploy, wait for the three services to go green, and open the app.

## After deploying

1. Open the `web` service's public URL and **create your account**. The first signup is yours.
2. Recommended: add `DISABLE_SIGNUPS=true` to the `web` service afterwards so strangers can't register on your instance.
3. Optional: add `OPENAI_API_KEY` to the `web` service to enable AI auto-tagging ([cost notes](https://docs.karakeep.com/administration/openai/)), or use [another AI provider](https://docs.karakeep.com/configuration/different-ai-providers/). Anthropic works too through its OpenAI-compatible API: set `OPENAI_API_KEY` to an Anthropic key, `OPENAI_BASE_URL=https://api.anthropic.com/v1/`, and `INFERENCE_TEXT_MODEL` and `INFERENCE_IMAGE_MODEL` to a Claude model (tested with `claude-haiku-5-5`).
4. Install the [mobile apps and browser extensions](https://docs.karakeep.com/using-karakeep/quick-sharing/) for one-tap saving.

More options (full-page archival, inference languages, etc.): [environment variables reference](https://docs.karakeep.com/configuration/environment-variables/).

## Updating

Versions are pinned: `web` on Karakeep 0.35.0, `chrome` on Karakeep's own headless Chrome image (`release` tag), `meilisearch` on v1.58.0. To upgrade Karakeep, change the `web` image tag to a newer version from the [releases list](https://github.com/karakeep-app/karakeep/releases) and redeploy; database migrations run on boot.

Meilisearch won't open a database written by an older version. When you bump its image, add `MEILI_UPGRADE_DB=true` to the `meilisearch` service for that one deploy (it migrates in place, one-way; remove it afterwards). Or wipe its volume and click `Reindex All Bookmarks` under Admin Settings > Background Jobs. See [Upgrading Meilisearch](https://docs.karakeep.com/administration/meilisearch-upgrade/).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| meilisearch | `getmeili/meilisearch:v1.58.0` | Database |
| web | `ghcr.io/karakeep-app/karakeep:0.35.0` | Web service |
| chrome | `ghcr.io/karakeep-app/karakeep-chrome:release` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MEILI_NO_ANALYTICS` | meilisearch | true | - |
| `PORT` | web | 3000 | Port Karakeep listens on |
| `DATA_DIR` | web | /data | - |
| `NEXTAUTH_SECRET` | web | (secret) | - |

## Configuration

- **Volume:** `/meili_data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/usr/local/bin/chrome-entrypoint.sh --disable-gpu --disable-dev-shm-usage --hide-scrollbars --disable-blink-features=AutomationControlled --window-size=1440,900`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/karakeep-2)
