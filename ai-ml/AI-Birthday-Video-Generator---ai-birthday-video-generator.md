# Deploy AI Birthday Video Generator on Railway

One-page AI birthday video generator on aibirthdayvideogenerator.com

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-birthday-video-generator)

## About

AI birthday video generator from a single photo: they pop champagne on a park bench, blow out a Scorpio cake, or light a crown cake at the car window. This template deploys a self-hostable one-page web app powered by the [AI Birthday Video Generator](https://aibirthdayvideogenerator.com/?utm_source=railway&utm_medium=template) API on `seedance-2-mini` (12-second 720p vertical 9:16 clips).

This template runs a single zero-dependency Node.js container (`san8888/abvg-video-starter:1.0.0`, multi-arch amd64/arm64) serving a web form and two API routes (`/api/generate` and `/api/status`). Provide your API key from [https://aibirthdayvideogenerator.com/settings/apikeys](https://aibirthdayvideogenerator.com/settings/apikeys); video runs use credits on your account at the rates on [https://aibirthdayvideogenerator.com/pricing](https://aibirthdayvideogenerator.com/pricing?utm_source=railway&utm_medium=template). Optionally set `ACCESS_PASSWORD` to keep your instance private.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| abvg-video-starter | `san8888/abvg-video-starter:1.0.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ABVG_API_KEY` | (secret) | Your AI Birthday Video Generator API key. Create one at https://aibirthdayvideogenerator.com/settings/apikeys |
| `ACCESS_PASSWORD` | (secret) | Optional password required in x-access-password header so only your group can generate clips. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/ai-birthday-video-generator)
