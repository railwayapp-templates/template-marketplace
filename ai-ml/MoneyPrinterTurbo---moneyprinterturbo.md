# Deploy MoneyPrinterTurbo on Railway

Generate short videos from a topic: AI script, voiceover, subtitles

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/moneyprinterturbo)

## About

[MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) is an open-source tool that turns a topic or keyword into a short video: it writes the script with an LLM, adds stock footage, a voiceover, subtitles and background music, and renders the result with FFmpeg.

This template runs the official `ghcr.io/harry0703/moneyprinterturbo:latest` image and serves its Streamlit web interface on port 8501. A persistent volume at `/MoneyPrinterTurbo/storage` keeps generated videos and task files across redeploys. Open the public URL after the deploy, expand the settings panel, choose an LLM provider and paste its API key, then add a free Pexels API key for stock footage. Keys entered in the interface are stored in the container's config file; enter them again after a redeploy if they are missing.

The web interface has no login of its own, so share the URL only with people you trust: anyone who opens it can spend your API keys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MoneyPrinterTurbo | `ghcr.io/harry0703/moneyprinterturbo:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/MoneyPrinterTurbo/storage`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/moneyprinterturbo)
