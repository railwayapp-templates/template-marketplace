# Deploy Caddy on Railway

Caddy web server with automatic HTTPS, serving a static welcome page

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/caddy-2)

## About

[Caddy](https://github.com/caddyserver/caddy) is a fast, extensible web server written in Go with a simple config format and automatic HTTPS.

This template runs the official `caddy:2` image on port 80 with a volume at `/data` for Caddy's state. It starts with the default Caddyfile that serves a welcome page; to host your own site or proxy, change the image's Caddyfile (`/etc/caddy/Caddyfile`) or mount your files into `/usr/share/caddy`. Railway terminates HTTPS in front, so use plain `:80` site blocks.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Caddy | `caddy:2` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/caddy-2)
