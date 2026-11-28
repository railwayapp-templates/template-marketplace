# Deploy LibreSpeed on Railway

Self-hosted HTML5 speed test for download, upload, ping and jitter

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librespeed-1)

## About

[LibreSpeed](https://github.com/librespeed/speedtest) is a lightweight, self-hosted HTML5 speed test: download, upload, ping and jitter measured in any browser, with no Flash, Java or app to install.

This template runs the official `ghcr.io/librespeed/speedtest:latest-alpine` image in standalone mode (one server that hosts both the test page and the backend) on port 8080. Telemetry is off, so nothing is stored and no database is needed. Open the URL and press Start.

Note: results measure the speed between the visitor and the Railway region the service runs in.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LibreSpeed | `ghcr.io/librespeed/speedtest:latest-alpine` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Observability

[View on Railway →](https://railway.com/deploy/librespeed-1)
