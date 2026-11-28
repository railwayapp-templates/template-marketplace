# Deploy AI Video Generator with Sound (Movoa) on Railway

One-page text to video and photo to video app with sound on the Movoa API

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-video-generator-with-sound-movoa)

## About

Unlimited AI video generator with sound: on paid plans the tenth take of a shot costs what the first did, and your first clip is free to make right now. This template is a one-page web app on the [Movoa](https://movoa.ai/?utm_source=railway&amp;utm_medium=template) API: type a prompt, including what we hear, and get the clip back with its soundtrack in a few minutes.

The template runs one small Node.js service from a prebuilt image (amd64 and arm64) with no npm dependencies. It serves a single page and two routes: one submits the prompt to Movoa's [text to video](https://movoa.ai/video/text-to-video) or [photo to video](https://movoa.ai/video/photo-to-video) endpoint, the other polls the task until the clip is ready. You provide your own Movoa API key, created at movoa.ai/settings/apikeys; each clip costs credits on that account, at the prices on movoa.ai/pricing. Set an access password so only people you tell can generate. There is no database and nothing to migrate.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| san8888/movoa-video-starter:latest | `san8888/movoa-video-starter:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `MOVOA_MODEL` | minimax-h3 | Video model: minimax-h3 (default), seedance-2-5, veo-3-1-fast, seedance-2, seedance-2-fast or seedance-2-mini. |
| `MOVOA_API_KEY` | (secret) | Your Movoa API key. Create one at https://movoa.ai/settings/apikeys; each clip costs credits on that account. |
| `ACCESS_PASSWORD` | (secret) | Password visitors must enter before generating, so strangers cannot spend your credits. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ai-video-generator-with-sound-movoa)
