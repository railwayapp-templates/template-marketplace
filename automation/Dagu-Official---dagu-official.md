# Deploy Dagu Official on Railway

Official Dagu template: local-first workflow orchestrator with a web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dagu-official)

## About

Dagu is a local-first workflow orchestrator. Workflows are YAML DAGs, and one binary runs the web UI, API, scheduler, and executors. Runtime state is stored in files, so no database or message broker is required. This is the official template maintained by the Dagu project.

This template runs the official `ghcr.io/dagucloud/dagu` image, which starts the web UI, API, and scheduler in one service. A Railway volume mounted at `/var/lib/dagu` keeps DAG definitions, run history, and logs across redeploys. Built-in authentication is enabled, and the first admin account is created from a generated password stored in the service variables. Keep the service at one replica, because the volume and the scheduler belong to a single instance. Railway mounts volumes as root, so the template runs Dagu as root to write to it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| dagu | `ghcr.io/dagucloud/dagu:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PGID` | 0 | Group ID Dagu runs as. 0 because Railway mounts volumes as root. |
| `PORT` | 8080 | Port the Dagu web UI and API listen on. |
| `PUID` | 0 | User ID Dagu runs as. 0 because Railway mounts volumes as root. |
| `DAGU_AUTH_MODE` | builtin | Authentication mode. builtin enables user accounts and roles. |
| `DAGU_PUBLIC_URL` | - | Public HTTPS URL of this Dagu server. |
| `DAGU_AUTH_BUILTIN_INITIAL_ADMIN_PASSWORD` | (secret) | Password for the first admin user. Used only when no users exist. |
| `DAGU_AUTH_BUILTIN_INITIAL_ADMIN_USERNAME` | (secret) | Username for the first admin user. Used only when no users exist. |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/dagu`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/dagu-official)
