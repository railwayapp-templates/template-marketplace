# Deploy Caddy on Railway

Caddy 2.11 static site or reverse proxy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/caddy-1)

## About

Caddy 2.11.7 on the official Alpine image gives you a web server that either serves static files from /srv or reverse-proxies a private Railway service when you set UPSTREAM.

This template runs the official Caddy 2.11.7 Alpine image through the onepush-dev wrapper as one Railway service named caddy. By default it serves static files from /srv, filled from the repo's www/ directory.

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

[View on Railway →](https://railway.com/deploy/caddy-1)
