# Deploy Caddy Redirects on Railway

Domain and URL redirects over HTTPS with Caddy redir

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-caddy-redirect-server)

## About

Caddy Redirects runs Caddy 2.11.7 as a redirect service on Railway. Old domains can point at the same service.

Your redirect rules live in a Caddyfile you control, running on Caddy 2.11.7 in your own Railway project.

This template runs one caddy service with redir lines for path moves and an optional map block for bulk tables.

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

[View on Railway →](https://railway.com/deploy/deploy-caddy-redirect-server)
