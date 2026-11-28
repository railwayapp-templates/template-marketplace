# Deploy Caddy Reverse Proxy on Railway

Put Caddy in front of a private Railway service

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-caddy-reverse-proxy-on-railway)

## About

This template deploys official Caddy 2.11.7 as one public front door for a private Railway service.

Caddy is an open-source web server and reverse proxy, and this template runs the official Caddy 2.11.7 image as one service.

Railway handles edge TLS, the private IPv6 network, and restarts. For path routing or basic auth, fork the repo and edit the Caddyfile.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| caddy | `ghcr.io/onepush-dev/caddy:2.11.7` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | HTTP listen port. Railway injects this automatically. | HTTP listen port. Railway injects this automatically. |
| `UPSTREAM` | Optional reverse-proxy target as host:port. When empty, Caddy serves static files from /srv. | Optional reverse-proxy target as host:port. When empty, serves static files from /srv. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters

[View on Railway →](https://railway.com/deploy/deploy-caddy-reverse-proxy-on-railway)
