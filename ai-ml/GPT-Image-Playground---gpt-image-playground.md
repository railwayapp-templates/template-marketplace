# Deploy GPT Image Playground on Railway

Browser playground for OpenAI-compatible image generation APIs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gpt-image-playground)

## About

[GPT Image Playground](https://github.com/CookSleep/gpt_image_playground) is a static web app for generating and editing images with OpenAI-compatible image APIs. It runs entirely in the browser.

This template runs the official `ghcr.io/cooksleep/gpt_image_playground:latest` image (nginx). No API key is stored on the server: each visitor opens the page and enters their own API URL and key in the settings, and they stay in that browser. The optional same-origin API proxy is left off on purpose, so the service cannot be used as an open proxy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| GPT Image Playground | `ghcr.io/cooksleep/gpt_image_playground:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/gpt-image-playground)
