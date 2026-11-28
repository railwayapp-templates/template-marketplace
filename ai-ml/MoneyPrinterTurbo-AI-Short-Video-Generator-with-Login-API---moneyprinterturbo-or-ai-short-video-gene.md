# Deploy MoneyPrinterTurbo | AI Short Video Generator with Login & API on Railway

AI short videos from a topic. Password-protected web UI and REST API.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/moneyprinterturbo-or-ai-short-video-gene)

## About

MoneyPrinterTurbo is an open-source AI short-video generator. Give it a topic: an LLM writes the script, stock footage is matched to it, a voice reads it and subtitles are burned in. You get a finished vertical or horizontal video for TikTok, Reels or YouTube Shorts.

This template builds the pinned MoneyPrinterTurbo release (v1.3.10) from source and runs it as one service with a Railway volume at `/data` for your settings, uploads and videos.

Things a bare MoneyPrinterTurbo deploy gets wrong on a public URL, handled here:

- **Anyone could use it.** Upstream's web UI has no login, so a stranger with the URL can spend your LLM credits. Here it sits behind a login with a generated password, and it works in Safari and on iPhone too.
- **The API would be open.** The REST API is on, behind a generated key (`x-api-key` header), so n8n, Make or your own code can order videos.
- **It would ship files nobody may redistribute.** Upstream bundles background music it says was taken from YouTube videos, and fonts owned by Microsoft and SinoType. This template removes them and uses Noto Sans CJK, an open font that covers Latin, Chinese, Japanese and Korean.
- **It would forget everything.** Settings and videos live on the volume and survive redeploys. The app runs as an unprivileged user.
- **It would drift.** The release is pinned and every Python dependency is installed from upstream's lock file with hash checking, so today's deploy and next month's are the same.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MoneyPrinterTurbo | [jean82290/moneyprinterturbo-railway](https://github.com/jean82290/moneyprinterturbo-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the public domain routes to. Leave as is. |
| `LLM_MODEL` | - | Optional. Model name as your provider spells it, e.g. gpt-4o-mini or gemini-2.5-flash. Can be set later in the web UI. |
| `LLM_API_KEY` | (secret) | Optional. API key of your LLM provider, used to write the video scripts. Can be set later in the web UI. |
| `MPT_API_KEY` | (secret) | Key for the REST API (generated). Send it as the x-api-key header. |
| `LLM_PROVIDER` | - | Optional. LLM provider that writes the scripts: openai, gemini, deepseek, anthropic, moonshot... Can be set later in the web UI. |
| `WEBUI_PASSWORD` | (secret) | Password for the web UI login (generated). Find it later in the service's Variables tab. |
| `WEBUI_USERNAME` | (secret) | Login name for the web UI. |
| `PEXELS_API_KEYS` | (secret) | Optional. Free Pexels API key(s) for stock footage, comma-separated (pexels.com/api). Can be set later in the web UI. |
| `MPT_TASK_RETENTION_DAYS` | 0 | Delete generated videos older than this many days. 0 keeps everything. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/moneyprinterturbo-or-ai-short-video-gene)
