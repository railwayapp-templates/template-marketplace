# Deploy Wetty on Railway

Wetty | Production Self-Hosted Stack deployment stack

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wetty)

## About

[WeTTY](https://github.com/butlerx/wetty) (**Web + TTY**) is an open-source browser-based terminal emulator (3,700+ ★) built on `xterm.js` and WebSockets. It provides full interactive terminal and SSH access over HTTP/HTTPS directly in any modern web browser without requiring local SSH clients or desktop tools.

This 1-click verified deployment template provisions WeTTY on Railway as a lightweight, zero-ops container behind Railway's native TLS edge proxy, eliminating the need for manual Nginx or Traefik reverse-proxy configuration.

This deployment stack provisions an isolated Node.js web terminal service (`wetty`) with automated SSL edge termination and WebSocket proxying:

- **Browser Terminal Engine (`wetty`):** Runs `wettyoss/wetty:latest` on port `3000`, serving the `xterm.js` web interface and handling bi-directional WebSocket terminal streams.
- **Native Edge TLS:** Railway's edge proxy automatically terminates HTTPS and upgrades WebSocket connections directly to the container, with `ALLOWEDORIGINS` pre-wired to your Railway public domain.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| wetty | `wettyoss/wetty:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/wetty)
