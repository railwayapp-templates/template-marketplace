# Deploy rallytv-stremio-addon on Railway

Private Rally.tv Addon for Stremio: live TV, events, and stage replays.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/rallytv-stremio-addon)

## About

A private [Stremio](https://www.stremio.com/) addon for [Rally.tv](https://www.rally.tv): live TV, WRC & ERC events, stage replays, highlights, search, and calendar-friendly schedules. Deploy your own instance, configure it with your Auth0 access token, and install the configured manifest URL in Stremio.

**Not affiliated with Rally.tv, WRC Promoter, or Red Bull.** Use with your own subscription only. This may conflict with Rally.tv’s Terms of Service — do not redistribute or host a public copy for others.

This template runs a single Node.js service that speaks the Stremio addon protocol and proxies clear HLS from Rally.tv. Demuxed audio/video is remuxed on the fly (system `ffmpeg`) so Stremio can seek and play. After deploy, open `/configure`, paste your Auth0 access token from a logged-in rally.tv session, then install the **configured** HTTPS manifest URL in Stremio — not the bare `/manifest.json`. Tokens are embedded in that install URL; keep it private. Optional locale, country, and base-URL variables can be set at deploy time; most users configure locale/country in the addon settings UI instead.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| rallytv-stremio-addon | [ChaseIngebritson/rallytv-stremio-addon](https://github.com/ChaseIngebritson/rallytv-stremio-addon) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ADDON_BASE_URL` | - | Optional absolute public base URL for remux stream links. Leave empty to use the Railway public domain automatically. |
| `RALLYTV_LOCALE` | en | Rally.tv API locale (default en). Also configurable later in the Stremio addon settings. |
| `RALLYTV_COUNTRY` | us | Rally.tv country code (default us). Also configurable later in the Stremio addon settings. |

## Configuration

- **Start command:** `npx tsx src/index.ts`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/rallytv-stremio-addon)
