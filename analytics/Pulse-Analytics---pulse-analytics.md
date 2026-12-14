# Deploy Pulse Analytics on Railway

Web analytics without cookies, from Ciphera, on your own server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pulse-analytics)

## About

Pulse Analytics is web analytics without cookies, from Ciphera. Pulse Community Edition is the version you host yourself, with all of Pulse's analytics and no limit on sites, events or people: the dashboard, real-time visitors, custom events, funnels and journeys, imports from other analytics tools, the public API and the MCP server for AI assistants.

This template runs six services: Pulse, Postgres, ClickHouse, Valkey and two browser containers, which check a site's install and draw the picture of each site you add. Railway gives Pulse its public address with HTTPS, and the template makes every password and key. Pulse starts with no account. While it has none, the Pulse service writes the address that creates the first account to its deploy logs: open that address, and the first run takes you through the rest. A new release comes out on the first Monday of each month.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ClickHouse | `ghcr.io/ciphera-net/pulse-ce-clickhouse:1.0.0` | Database |
| Valkey | `valkey/valkey:8-alpine@sha256:bed06242130285d540e3ab29a3a4128b72a05aeef0753d89320d5c1bd9a3998f` | Database |
| Postgres | `postgres:16-alpine@sha256:a0aa83bb6b608d6d3471e79745b6be0fd25f09d1ae6a2ad87bb4b0074816ffbf` | Database |
| Runner | `ghcr.io/ciphera-net/pulse-ce-runner:1.0.0` | Worker |
| Pulse | `ghcr.io/ciphera-net/pulse-ce:1.0.0` | Web service |
| Pictures | `ghcr.io/ciphera-net/pulse-ce-runner:1.0.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | The ClickHouse user Pulse signs in as. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Railway made one for you. To use your own, type 16 to 128 letters and digits. |
| `VALKEY_PASSWORD` | Valkey | (secret) | Railway made one for you. To use your own, type 16 to 128 letters and digits. |
| `POSTGRES_DB` | Postgres | pulse | The database that holds Pulse's accounts, sites and settings. |
| `POSTGRES_USER` | Postgres | (secret) | The Postgres user Pulse signs in as. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Railway made one for you. To use your own, type 16 to 128 letters and digits. |
| `PORT` | Runner | 8086 | The port this browser container listens on in Railway's private network. |
| `RUNNER_MODE` | Runner | lighthouse | The job of this browser container. With lighthouse, it checks a site's install. |
| `RUNNER_EGRESS_PROXY` | Runner | on | With on, the browser sends every request through the container's own proxy, which refuses any address that is not public. |
| `LIGHTHOUSE_RUNNER_TOKEN` | Runner | (secret) | The token the server needs to use this browser container. Railway made one for you. |
| `PORT` | Pulse | 8000 | The port Pulse listens on in its container. The public domain sends traffic to this port. |
| `REDIS_URL` | Pulse | - | How Pulse reaches Valkey on Railway's private network, with the password from the Valkey service. |
| `PUBLIC_URL` | Pulse | - | The address of your Pulse dashboard, starting with https://. If you connect your own domain to this service, set this to that address. |
| `SECRET_KEY` | Pulse | (secret) | The server derives its keys from this value. Railway made one for you. Keep a copy somewhere safe, because a different key signs everyone out and makes stored two-step codes unreadable. |
| `SETUP_CODE` | Pulse | - | The code that creates the first account. Railway made one for you. To use your own, type 16 to 128 letters, digits, - or _. |
| `DATABASE_URL` | Pulse | - | How Pulse reaches Postgres on Railway's private network, with the password from the Postgres service. |
| `CLICKHOUSE_ADDR` | Pulse | - | The address of ClickHouse on Railway's private network. |
| `PULSE_TELEMETRY` | Pulse | on | Once a day, Pulse sends Ciphera its version number and a random install ID, and the dashboard tells you when an update is out. Set it to off to turn the check-in off; the server then sends nothing and shows no update notice. |
| `TRUSTED_PROXIES` | Pulse | 0.0.0.0/0,::/0 | The proxies Pulse takes a visitor's address from. Railway's edge replaces any address a visitor's browser sends, so the template trusts every proxy in front of Pulse. |
| `PICTURE_RUNNER_URL` | Pulse | - | The address of the browser container that draws the picture of each site you add. |
| `CLICKHOUSE_PASSWORD` | Pulse | (secret) | The ClickHouse password, from the ClickHouse service. |
| `CLICKHOUSE_USERNAME` | Pulse | (secret) | The ClickHouse user Pulse signs in as. It must match CLICKHOUSE_USER on the ClickHouse service. |
| `PICTURE_RUNNER_TOKEN` | Pulse | (secret) | The token for the browser container that draws the picture of each site you add, from the Pictures service. |
| `LIGHTHOUSE_RUNNER_URL` | Pulse | - | The address of the browser container that checks a site's install. |
| `LIGHTHOUSE_RUNNER_TOKEN` | Pulse | (secret) | The token for the browser container that checks a site's install, from the Runner service. |
| `PORT` | Pictures | 8086 | The port this browser container listens on in Railway's private network. |
| `RUNNER_MODE` | Pictures | picture | The job of this browser container. With picture, it draws the picture of each site you add. |
| `RUNNER_EGRESS_PROXY` | Pictures | on | With on, the browser sends every request through the container's own proxy, which refuses any address that is not public. |
| `PICTURE_RUNNER_TOKEN` | Pictures | (secret) | The token the server needs to use this browser container. Railway made one for you. |

## Configuration

- **Volume:** `/var/lib/clickhouse`
- **Start command:** `/bin/sh -c 'exec valkey-server --save "" --appendonly no --hide-user-data-from-log yes --maxmemory 256mb --maxmemory-policy allkeys-lru --requirepass "$VALKEY_PASSWORD"'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/pulse-analytics)
