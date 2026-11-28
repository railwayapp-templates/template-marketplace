# Deploy n8n 3.0 on Railway

n8n 3.0 with Postgres and JS + Python task runners

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deploy-n8n-30-with-python-runners)

## About

This template runs n8n 3.0.1 with Postgres 18 and a separate task-runner sidecar, so Code-node JavaScript and Python both execute outside the main process.

This template runs n8n 3.0.1 the way n8n recommends for production: the main n8n service uses the `n8nio/n8n:3.0.1` image, and a separate `n8n-runners` sidecar uses `n8nio/runners:3.0.1` so Code node JavaScript and Python execute outside the main process.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | `n8nio/n8n:3.0.1` | Web service |
| n8n-runners | `n8nio/runners:3.0.1` | Worker |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | n8n | UTC | Container timezone. |
| `PORT` | n8n | 5678 | Container port Railway routes the public domain to (5678). |
| `DB_TYPE` | n8n | postgresdb | Database engine; postgresdb uses the bundled Postgres. |
| `N8N_HOST` | n8n | - | Public hostname of the editor, from the Railway domain. |
| `N8N_PORT` | n8n | 5678 | Port the n8n editor and webhooks listen on (5678). |
| `N8N_PROTOCOL` | n8n | https | Public protocol; Railway terminates TLS, so https. |
| `N8N_PROXY_HOPS` | n8n | 1 | Trust one proxy hop (Railway edge) for client IPs. |
| `N8N_USER_FOLDER` | n8n | /home/node | Parent of the .n8n folder; keeps data on the /home/node/.n8n volume. |
| `N8N_WEBHOOK_URL` | n8n | - | Base URL for test and production webhooks (replaces WEBHOOK_URL in 3.0). |
| `GENERIC_TIMEZONE` | n8n | UTC | Default timezone for Schedule triggers. |
| `N8N_RUNNERS_MODE` | n8n | external | external: Code nodes run in the n8n-runners sidecar, not inside n8n. |
| `DB_POSTGRESDB_HOST` | n8n | - | Postgres private hostname (reference). |
| `DB_POSTGRESDB_PORT` | n8n | - | Postgres port (reference). |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user (reference). |
| `N8N_ENCRYPTION_KEY` | n8n | - | Key that encrypts saved credentials; generated per deploy. Back it up, never change it. |
| `N8N_LISTEN_ADDRESS` | n8n | :: | Bind address; :: listens on IPv4 and IPv6. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public URL of the editor used in emails and links. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Delete old execution data automatically. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database name (reference). |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password (reference to the generated secret). |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n | (secret) | Shared secret the runners use to join the broker; generated per deploy. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 336 | Hours to keep execution data before pruning (336 = 14 days). |
| `N8N_DIAGNOSTICS_ENABLED` | n8n | false | Send anonymous telemetry to n8n (off). |
| `N8N_RUNNERS_BROKER_PORT` | n8n | 5679 | Task broker port on the private network (5679). |
| `N8N_NATIVE_PYTHON_RUNNER` | n8n | true | Enable the native Python runner for Python Code nodes. |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n | 300 | Max seconds a Code node task may run (300; 3.0 default is 60). |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n | filesystem | Store binary data on the volume (filesystem). |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n | false | Allow unverified community nodes from npm (off by default in 3.0). |
| `N8N_RUNNERS_BROKER_LISTEN_ADDRESS` | n8n | :: | Broker bind address; :: so the sidecar can reach it privately. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n | true | Lock the settings file to 0600. |
| `TZ` | n8n-runners | UTC | Container timezone. |
| `GENERIC_TIMEZONE` | n8n-runners | UTC | Default timezone for code running in the runners. |
| `N8N_RUNNERS_AUTH_TOKEN` | n8n-runners | (secret) | Shared runner secret, referenced from the n8n service. |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n-runners | 300 | Max seconds per Code task; match the n8n value. |
| `N8N_RUNNERS_MAX_CONCURRENCY` | n8n-runners | 5 | Max Code tasks each runner handles at once. |
| `N8N_RUNNERS_TASK_BROKER_URI` | n8n-runners | - | Private URL of the n8n task broker. |
| `N8N_RUNNERS_AUTO_SHUTDOWN_TIMEOUT` | n8n-runners | 15 | Idle seconds before a runner stops; relaunched on demand. |
| `POSTGRES_DB` | Postgres | railway | Database created on first start. |
| `DATABASE_URL` | Postgres | - | Private connection string for the database. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated per deploy. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/deploy-n8n-30-with-python-runners)
