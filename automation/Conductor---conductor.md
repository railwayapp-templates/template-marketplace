# Deploy Conductor on Railway

Workflow orchestration engine with UI, password-protected

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/conductor)

## About

[Conductor](https://github.com/conductor-oss/conductor) is an open source workflow orchestration engine: define long-running workflows as JSON, run workers in any language, and watch executions in a web UI.

This template runs the official `conductoross/conductor:next` image (server plus UI) with its built-in SQLite storage on a persistent volume at `/data`, so no separate database is needed. Conductor itself has no authentication, so the template puts HTTP basic auth in front of the whole site (UI and `/api`): the username is `admin` and the password is the generated `CONDUCTOR_PASSWORD` variable on the service. Open the public URL, sign in, and the Conductor UI appears. Workers and SDK clients reach the API at `https:///api` with the same basic-auth credentials.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Conductor | `conductoross/conductor:next` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CONDUCTOR_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c "echo 'admin:{PLAIN}'$CONDUCTOR_PASSWORD > /etc/nginx/.htpasswd && sed -i 's#server_name conductor;#server_name conductor; auth_basic Conductor; auth_basic_user_file /etc/nginx/.htpasswd; location = /healthz { auth_basic off; return 200 ok; }#' /etc/nginx/conf.d/default.conf && export SPRING_DATASOURCE_URL='jdbc:sqlite:/data/conductor.db?busy_timeout=15000&journal_mode=WAL' && exec /bin/sh /app/startup.sh"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/conductor)
