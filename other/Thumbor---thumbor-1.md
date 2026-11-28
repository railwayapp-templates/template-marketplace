# Deploy Thumbor on Railway

Smart on-demand image cropping, resizing and filtering service

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/thumbor-1)

## About

[Thumbor](https://github.com/thumbor/thumbor) is a smart imaging service. It crops, resizes, flips and filters images on demand, using face and feature detection to find the important part of a picture, and returns the result from a URL.

This template runs the official `ghcr.io/thumbor/thumbor:latest` image on port 8080, with a generated configuration file. It is stateless: no volume or database. Thumbor allows unsigned `/unsafe/` URLs by default, which would make a public instance an open image proxy for anyone. This template turns that off (`ALLOW_UNSAFE_URL = False`) and generates a random `SECURITY_KEY`, shown in the service Variables tab. Every request must carry an HMAC signature made with that key (see the [libthumbor](https://github.com/thumbor/libthumbor) clients and the [security docs](https://thumbor.readthedocs.io/en/latest/security.html)). Open `/healthcheck` to confirm the server is up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Thumbor | `ghcr.io/thumbor/thumbor:latest` | Web service |

## Configuration

- **Start command:** `sh -c 'printf "ALLOW_UNSAFE_URL = False\nSECURITY_KEY = \"%s\"\n" "$SECURITY_KEY" > /tmp/thumbor.conf && exec thumbor -c /tmp/thumbor.conf -i 0.0.0.0 -p 8080'`
- **Healthcheck:** `/healthcheck`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/thumbor-1)
