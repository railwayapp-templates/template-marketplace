# Deploy Home Assistant on Railway

Home Assistant — local-first smart home automation hub

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/home-assistant-1)

## About

Home Assistant is the open-source home automation platform that puts local control and privacy first — automations, dashboards, and hundreds of integrations for lights, sensors, media, and more, all running on your own server with no cloud account required. One click deploys the official image (homeassistant/home-assistant 2026.11.2, Apache-2.0) as a single service: the owner account is seeded on first boot, the port is mapped automatically, and your entire configuration survives redeploys on a Railway volume. The deploy form has one generated field — the owner account password — and nothing else to fill in. On first boot the owner account (`admin` + your generated password) is created automatically through the onboarding API, and the site is ready: log in, finish the two quick onboarding screens (location, units), and start building automations.

Home Assistant runs as one Python 3.13 service from the official image, pinned by digest (manifest list sha256:493a07e8…), under s6. Everything lives on a single Railway volume at `/config` (configuration, `.storage`, SQLite history database) and survives redeploys. Railway's injected `PORT` is passed to Home Assistant as the upstream `SETUP_PORT` env var by the wrapper entrypoint on every boot — the supported way to set the listen port (HA 2026.11 trials a YAML `http: server_port:` for 5 minutes, then reverts to 8123, so the port is deliberately kept out of the config file) — and the wrapper writes the reverse-proxy trust settings (`use_x_forwarded_for` + `trusted_proxies`) into HA's `.storage/http` store, since without them HA answers HTTP 400 to every request from the Railway edge. The healthcheck is `/auth/authorize` (authorize page, unauthenticated, 200). The marketplace incumbents ship the moving `:latest` tag with no port handling and no seeded account; this template fixes the usual failure modes (pinned digest, PORT remap, volume persistence, generated owner password).

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| home-assistant | [INAPP-Mobile/home-assistant](https://github.com/INAPP-Mobile/home-assistant) | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `HA_ADMIN_PASSWORD` | (secret) |

## Configuration

- **Healthcheck:** `/auth/authorize`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/config`

**Category:** Automation · **Languages:** Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/home-assistant-1)
