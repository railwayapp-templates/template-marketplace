# Deploy CyberChef on Railway

The Cyber Swiss Army Knife: encode, decode, hash and analyse data

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cyberchef-2)

## About

[CyberChef](https://github.com/gchq/CyberChef) is a web app from GCHQ for encoding, decoding, encrypting, compressing and analysing data by chaining operations into a "recipe".

This template runs the official `ghcr.io/gchq/cyberchef:latest` image (nginx serving a static app on port 8080). It is stateless and everything runs in the browser, so no volume, database or configuration is needed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CyberChef | `ghcr.io/gchq/cyberchef:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/cyberchef-2)
