# Deploy Hermes AI Agent on Railway

Hermes Agent - Official Stable | Herme Webapp w/ built-in backup + memory support

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-ai-agent)

## About

![Hermes Agent Webapp chat](https://raw.githubusercontent.com/ninja-templates/icons/main/hermes-webapp-chat.png)

Run Nous Hermes Agent 24/7 on Railway with the new gateway Webapp, persistent memory, skills, routines and messaging. This template runs the official Nous image, Hermes Agent stable channel, live tested on Railway.

Not the deprecated dashboard. Hermes replaced the old web dashboard with the gateway Webapp, and this template starts in Webapp mode from the first boot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hermes | `nousresearch/hermes-agent:stable` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port Railway healthcheck probes; matches the Hermes dashboard port. |
| `API_SERVER_KEY` | - | Generated API key required to call the gateway API. Keep it secret. |
| `API_SERVER_HOST` | 0.0.0.0 | Bind address for the gateway API. |
| `API_SERVER_PORT` | 8642 | Port for the gateway API. |
| `HERMES_DASHBOARD` | 0 | Disable the deprecated Hermes web dashboard; the gateway Webapp is used instead. |
| `API_SERVER_ENABLED` | true | Enable the OpenAI compatible gateway API. |
| `HERMES_DASHBOARD_HOST` | 0.0.0.0 | Bind address for the Hermes web dashboard. |
| `HERMES_DASHBOARD_PORT` | 8080 | Port for the Hermes web dashboard. Public networking forwards to this port. |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | (secret) | Generated secret used to sign dashboard basic auth sessions. |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | (secret) | Choose a password for dashboard basic auth. |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | (secret) | Choose a username for dashboard basic auth, e.g. admin. |

## Configuration

- **Start command:** `/bin/sh -c 'export PATH="/opt/hermes/.venv/bin:/opt/hermes/bin:$PATH"; export HERMES_HOME="${HERMES_HOME:-/opt/data}"; mkdir -p "$HERMES_HOME"; chown -R hermes "$HERMES_HOME" 2>/dev/null || true; chmod -R a+rwX "$HERMES_HOME" 2>/dev/null || true; [ -f "$HERMES_HOME/config.yaml" ] || cp /opt/hermes/cli-config.yaml.example "$HERMES_HOME/config.yaml" 2>/dev/null || true; touch "$HERMES_HOME/config.yaml" 2>/dev/null || true; chown hermes "$HERMES_HOME/config.yaml" 2>/dev/null || true; chmod 666 "$HERMES_HOME/config.yaml" 2>/dev/null || true; cfg() { if [ "$(id -u)" = "0" ] && id hermes >/dev/null 2>&1 && command -v gosu >/dev/null 2>&1; then gosu hermes hermes "$@"; elif [ "$(id -u)" = "0" ] && id hermes >/dev/null 2>&1 && command -v runuser >/dev/null 2>&1; then runuser -u hermes -- hermes "$@"; else hermes "$@"; fi; }; cfg config set webapp.enabled true || hermes config set webapp.enabled true; cfg config set webapp.host 0.0.0.0 || hermes config set webapp.host 0.0.0.0; cfg config set webapp.port "${PORT:-8080}" || hermes config set webapp.port "${PORT:-8080}"; [ -n "$RAILWAY_PUBLIC_DOMAIN" ] && { cfg config set webapp.public_url "https://$RAILWAY_PUBLIC_DOMAIN" || hermes config set webapp.public_url "https://$RAILWAY_PUBLIC_DOMAIN"; }; chown -R hermes "$HERMES_HOME" 2>/dev/null || true; chmod -R a+rwX "$HERMES_HOME" 2>/dev/null || true; chmod 666 "$HERMES_HOME/config.yaml" 2>/dev/null || true; exec /opt/hermes/docker/entrypoint-dispatch.sh gateway run'`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-ai-agent)
