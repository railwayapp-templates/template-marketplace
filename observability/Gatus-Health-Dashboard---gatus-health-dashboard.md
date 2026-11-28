# Deploy Gatus Health Dashboard on Railway

Gatus health dashboard that monitors endpoints, kept behind an auth gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gatus-health-dashboard)

## About

Gatus is a developer-oriented health dashboard. It checks services over HTTP, TCP, DNS and other protocols and evaluates conditions on status code, response time, body and certificate expiry.

This template runs the official Gatus v5.38.0 image, pinned by digest, on Railway's private network, behind an authenticating gateway that is the only public service. Open the gateway's domain and sign in as `admin` with the generated `GATEWAY_PASSWORD` from the Auth Gateway service's variables; no request reaches Gatus without it. This template runs the configuration bundled in the official image, which monitors sample endpoints and keeps results in memory, so history is lost on restart. To monitor your own services or keep data, supply your own Gatus configuration file, for example through a derived image. Alerting providers you configure may send messages through third-party services.

### Deploy and sign in

1. Deploy the template and wait for the health check to pass.
2. Open the Auth Gateway domain and sign in at the prompt as `admin` with the `GATEWAY_PASSWORD` value from the Auth Gateway service's variables.
3. Open the service URL to see the health dashboard.
4. Supply your own Gatus configuration to choose which endpoints are monitored.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Auth Gateway | `caddy:2.11.9-alpine@sha256:0bbb055bda6793c999bde78b1b5ce3e89f829fb031af2cf50056ea1246559fee` | Web service |
| gatus | `ghcr.io/twin/gatus:v5.38.0@sha256:085ed63da963728965d00a3c78aa6167e3bf135218485b893201758e079e8415` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Auth Gateway | 8080 | Port the authenticating gateway listens on. |
| `GATEWAY_USER` | Auth Gateway | (secret) | Username for the gateway sign-in prompt. |
| `GATEWAY_PASSWORD` | Auth Gateway | (secret) | Password for the gateway sign-in prompt. Railway generates it; every request to the app needs it. |
| `GATEWAY_UPSTREAM` | Auth Gateway | - | The app's private address. The app has no public domain. |
| `GATEWAY_DENIAL_MARKER` | Auth Gateway | - | Random marker the gateway puts on its own refusals so the smoke probes can tell them from the app's. Railway generates it; never share it with the app. |
| `PORT` | gatus | 8080 | HTTP port the Gatus dashboard listens on. |
| `GATUS_LOG_LEVEL` | gatus | INFO | Log verbosity: DEBUG, INFO, WARN, ERROR or FATAL. |

## Configuration

- **Start command:** `/bin/sh -ec '[ "${#GATEWAY_PASSWORD}" -ge 16 ] || { echo "GATEWAY_PASSWORD is required (16 or more characters); refusing to start" >&2; exit 64; }; [ "${#GATEWAY_DENIAL_MARKER}" -ge 16 ] || { echo "GATEWAY_DENIAL_MARKER is required (16 or more characters); refusing to start" >&2; exit 64; }; [ -n "${GATEWAY_USER:-}" ] && [ -n "${GATEWAY_UPSTREAM:-}" ] && [ -n "${PORT:-}" ] || { echo "GATEWAY_USER, GATEWAY_UPSTREAM and PORT are required" >&2; exit 64; }; GATEWAY_PASSWORD_HASH="$(printf "%s\n" "$GATEWAY_PASSWORD" | caddy hash-password)"; export GATEWAY_PASSWORD_HASH; unset GATEWAY_PASSWORD; printf "%s\n" "{" "admin off" "auto_https off" "persist_config off" "}" ":{\$PORT} {" "handle /__gateway/health {" "header X-Gateway-Responder health" "respond \"ok\" 200" "}" "handle {" "basic_auth bcrypt autopilot-gateway {" "{\$GATEWAY_USER} {\$GATEWAY_PASSWORD_HASH}" "}" "reverse_proxy {\$GATEWAY_UPSTREAM} {" "header_up -Authorization" "header_down -X-Gateway-Denial" "}" "}" "handle_errors 401 {" "header X-Gateway-Denial {\$GATEWAY_DENIAL_MARKER}" "}" "}" >/tmp/gateway.Caddyfile; exec caddy run --config /tmp/gateway.Caddyfile --adapter caddyfile'`
- **Healthcheck:** `/__gateway/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`

**Category:** Observability

[View on Railway →](https://railway.com/deploy/gatus-health-dashboard)
