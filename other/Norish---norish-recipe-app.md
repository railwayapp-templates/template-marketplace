# Deploy Norish on Railway

Shared recipes, meal plans and live grocery lists. Plan to Eat alternative.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/norish-recipe-app)

## About

![Norish self-hosted recipe app dashboard showing recipe cards, the weekly meal plan and a shared grocery list](https://raw.githubusercontent.com/norish-recipes/norish/main/apps/docs/static/img/screenshots/dashboard-web-light.jpg)

Deploy Norish on Railway and give your family one shared home for recipes, meal plans and grocery lists. Norish is a realtime recipe app with **1,500+ GitHub stars**, open source under AGPL-3.0, that imports recipes from websites, YouTube, Instagram, photos and pasted text. Plan to Eat costs $49/year; self-hosting Norish costs a few dollars a month, and every recipe stays in your own database.

---

Running Norish yourself normally means a Compose file with four containers, a reverse proxy, TLS, matching secrets on two services and a volume plan for three of them. It is a weekend project before anyone in the family adds a single recipe.

This template does that wiring for you. Railway creates all four services, links them with private hostnames, issues an HTTPS domain, generates the master key and every password, and restarts anything that stops. Grocery lists sync live across phones through Valkey, so two people shopping at once see each other's ticks instantly.

**Norish is beta software, and URL import needs a quick test.** The pinned release is `v0.27.0-beta`, so expect frequent changes between versions. Importing from a recipe website goes through the Obscura headless browser on the private network; after your first deploy, import one URL to confirm it works before you rely on it. Imports from photos and pasted text do not use Obscura.

Typical cost: **about $5 to $10/month** on Railway for the four services. Plan to Eat is $5.95/month or $49/year per account, while one Norish instance serves your whole household.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| norish | `norishapp/norish:v0.27.0-beta` | Web service |
| obscura | `norishapp/obscura:0.2.7-norish.1` | Worker |
| valkey | `valkey/valkey:9-alpine` | Database |
| postgres | `postgres:17-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `AUTH_URL` | norish | - | Public HTTPS address of Norish (used for sign-in redirects and links); follows the Railway domain |
| `MASTER_KEY` | norish | - | Generated base64 key (32 bytes) that derives Norish's auth, encryption and HMAC keys; keep it stable or stored secrets become unreadable |
| `VALKEY_URL` | norish | - | Valkey connection string with the generated password, used for realtime events and job queues |
| `DATABASE_URL` | norish | - | Postgres connection string built from the postgres service's private domain and password |
| `OBSCURA_ENDPOINT` | norish | - | Private WebSocket address of the Obscura headless browser used to render recipe pages for URL import |
| `OBSCURA_CDP_TOKEN` | norish | (secret) | Shared token Norish sends to Obscura; references the obscura service's token |
| `OBSCURA_CDP_TOKEN` | obscura | (secret) | Generated token a client must present to drive the headless browser; shared with norish |
| `VALKEY_PASSWORD` | valkey | (secret) | Generated password required by Valkey (set through its start command); shared with norish through VALKEY_URL |
| `POSTGRES_PASSWORD` | postgres | (secret) | Generated password of the postgres superuser; shared with norish through DATABASE_URL |

## Configuration

- **Healthcheck:** `/api/v1/health/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/uploads`
- **Start command:** `sh -c 'exec valkey-server --requirepass "$VALKEY_PASSWORD" --appendonly yes --dir /data --bind "* -::*"'`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql`

**Category:** Other

[View on Railway →](https://railway.com/deploy/norish-recipe-app)
