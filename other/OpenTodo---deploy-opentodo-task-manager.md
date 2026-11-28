# Deploy OpenTodo on Railway

Local-first task manager with CalDAV, REST API and mobile apps

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-opentodo-task-manager)

## About

This template deploys OpenTodo, a free and open-source local-first task manager, as one service on Railway with a persistent volume for its SQLite database.

OpenTodo is free, AGPL-3.0 licensed software, and this template runs it on Railway so the data stays in a volume you control.

This is independent community packaging of OpenTodoApp/OpenTodo v1.5.0. It is not affiliated with or endorsed by OpenTodo.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opentodo | `ghcr.io/onepush-dev/opentodo:1.5.0` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OPENTODO_BASE_URL` | - | Public URL users open; passkeys and cookies are bound to it |
| `OPENTODO_SETUP_TOKEN` | (secret) | Secret asked once when creating the owner account |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/deploy-opentodo-task-manager)
