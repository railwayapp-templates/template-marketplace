# Deploy Caddy on Railway

Put one public Caddy front door in front of your private services.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/caddy-reverse-proxy)

## About

![Caddy logo](https://github.com/caddyserver.png)

Caddy is an open source **web server and reverse proxy** known for its simple configuration file, the Caddyfile, and sensible defaults. This template runs Caddy as a single public front door on Railway: point it at a private service and Caddy forwards traffic to it over Railway's private network, compresses responses and adds forwarding headers. Leave the target empty and it serves static files instead. Caddy is Apache-2.0 licensed with about 79,000 GitHub stars, and v2.11.9 shipped in November 2026; this template runs Caddy 2.11.7. Railway terminates HTTPS at its edge, so you get a TLS-protected domain without managing certificates. Commercial gateways and load balancers often bill per hour plus traffic. Caddy on Railway usually costs only a few dollars a month because it uses very little memory.

---

Many apps on Railway should not face the internet directly: an admin dashboard without a login, an internal API, or a service that only speaks plain HTTP. Putting a small proxy in front lets you keep those services private while one hardened entry point handles public traffic.

**Reverse proxy.** Set `UPSTREAM` to a private address such as `myapp.railway.internal:3000`, and Caddy forwards every request to it, adding `X-Forwarded-Proto` and `X-Real-IP` headers.

**Static file server.** With `UPSTREAM` empty, Caddy serves files from `/srv`, which is handy for a landing page or a single-page app in a forked image.

**Compression.** Responses are compressed with gzip and zstd on the way out, even when the upstream app does not compress.

**Private networking.** Traffic between Caddy and your app stays on Railway's internal network, so the app itself needs no public domain.

**Readable config.** The Caddyfile is short and easy to change: add basic authentication, route `/api` and `/` to different services, or set security and cache headers.

**Tiny footprint.** Caddy is a single Go binary that idles at a few tens of megabytes of memory.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| caddy | `ghcr.io/onepush-dev/caddy:2.11.7` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | HTTP listen port. Railway injects this automatically. |
| `UPSTREAM` | - | Optional reverse-proxy target as host:port. When empty, serves static files from /srv. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters

[View on Railway →](https://railway.com/deploy/caddy-reverse-proxy)
