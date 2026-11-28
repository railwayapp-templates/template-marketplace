# Deploy Alma Relay on Railway

Self-hosted relay for Alma Remote Access, phone to desktop

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-alma-relay-remote-access)

## About

This template deploys the open-source Alma Relay as one Railway service, so the phone-to-desktop link for Alma Remote Access runs on infrastructure you control.

Alma Relay is MIT-licensed software, and this template runs the unmodified upstream image as one stateless Node service on Railway.

Railway handles HTTPS, WebSocket termination, the public domain, and the /healthz health check.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| alma-relay | `ghcr.io/onepush-dev/alma-relay:1.4.0` | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `RELAY_REGISTRATION_KEY` | Shared key desktops must present to register (generated per deploy); paste it into Alma → Remote Access as the token |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-alma-relay-remote-access)
