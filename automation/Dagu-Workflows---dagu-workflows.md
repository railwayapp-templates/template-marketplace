# Deploy Dagu Workflows on Railway

Dagu YAML workflows on a cron scheduler with login and persistent history

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dagu-workflows)

## About

Dagu is a workflow engine and cron scheduler with a web UI. You write workflows as YAML DAGs of shell steps, and one Dagu process serves the UI and REST API, runs the scheduler and executes the steps. This template runs the official Dagu 2.27.0 image with a generated admin login and a volume that keeps your DAGs and their run history.

The template deploys one Dagu service with a 5,000 MB volume at `/var/lib/dagu`. Sign in as `admin` with the generated `DAGU_AUTH_BUILTIN_INITIAL_ADMIN_PASSWORD` from the service's Variables tab; Dagu creates that account on the first boot and closes its setup page; keep the variable set. Dagu's built-in login protects the UI, the API and the MCP endpoint. DAG definitions, run history, logs, step outputs, users and keys are written to the volume, so scheduled workflows and their history survive restarts and redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Dagu | `ghcr.io/dagucloud/dagu:2.27.0@sha256:399dda807f532df9e17bcea6fa836b79f5700c3c13ca2f62fc0c1e45cab8e286` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Listener Railway routes the public domain and health check to; keep equal to DAGU_PORT. |
| `DAGU_TZ` | Etc/UTC | Default time zone for cron schedules and the UI. A DAG can override it with its own timezone. |
| `DAGU_PORT` | 8080 | Port the Dagu web UI and API listen on. |
| `DAGU_AUTH_MODE` | builtin | Dagu's built-in login with JWT sessions and API keys. The start command accepts only builtin, or basic with a 16+ character DAGU_AUTH_BASIC_PASSWORD. |
| `DAGU_AUTH_BUILTIN_INITIAL_ADMIN_PASSWORD` | (secret) | Generated password Dagu uses to create the admin account whenever none exists. Keep it set (16+ characters) or the service refuses to start; changing it later does not change the login. |
| `DAGU_AUTH_BUILTIN_INITIAL_ADMIN_USERNAME` | (secret) | Username of the admin account Dagu creates on the first boot. |

## Configuration

- **Start command:** `/bin/sh -ec 'mode="${DAGU_AUTH_MODE:-builtin}"; case "$mode" in builtin) n=$(printf %s "$DAGU_AUTH_BUILTIN_INITIAL_ADMIN_PASSWORD" | LC_ALL=C.UTF-8 wc -m) || n=0; if ! [ "$n" -ge 16 ]; then echo "Dagu refused to start: DAGU_AUTH_BUILTIN_INITIAL_ADMIN_PASSWORD must stay set to 16 or more characters" >&2; exit 64; fi ;; basic) n=$(printf %s "$DAGU_AUTH_BASIC_PASSWORD" | LC_ALL=C.UTF-8 wc -m) || n=0; if ! [ "$n" -ge 16 ]; then echo "Dagu refused to start: DAGU_AUTH_MODE=basic needs DAGU_AUTH_BASIC_PASSWORD of 16 or more characters" >&2; exit 64; fi ;; *) echo "Dagu refused to start: DAGU_AUTH_MODE must be builtin or basic" >&2; exit 64 ;; esac; if [ -z "${DAGU_PUBLIC_URL:-}" ] && [ -n "${RAILWAY_PUBLIC_DOMAIN:-}" ]; then export DAGU_PUBLIC_URL="https://${RAILWAY_PUBLIC_DOMAIN}"; fi; chown "${PUID:-1000}:${PGID:-1000}" /var/lib/dagu; exec /usr/local/bin/tini -g -- /entrypoint.sh dagu start-all'`
- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/dagu`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/dagu-workflows)
