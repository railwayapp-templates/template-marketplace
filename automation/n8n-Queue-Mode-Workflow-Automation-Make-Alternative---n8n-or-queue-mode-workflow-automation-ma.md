# Deploy n8n | Queue Mode Workflow Automation (Make Alternative) on Railway

Zapier alternative: worker, Postgres, Redis, locked owner, tested updates

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-or-queue-mode-workflow-automation-ma)

## About

n8n is a workflow automation tool with 400+ integrations, AI agents and a visual editor. Connect apps and APIs, react to webhooks, run jobs on a schedule, and write JavaScript where you need it. It is a self-hosted alternative to Zapier and Make, with no limit on executions and your data on your own server.

![The n8n workflow editor](https://raw.githubusercontent.com/n8n-io/n8n/ac04857678b09b9cb72c63c3f6c32bce4d0142a6/assets/n8n-screenshot-readme.png)

This template runs n8n in queue mode: the n8n service serves the editor and takes webhooks, and a separate n8n Worker runs every execution. Postgres and Redis sit on Railway's private network, each with its own volume.

A plain n8n install shows a setup page where the first visitor becomes the owner. This template creates the owner from `N8N_OWNER_EMAIL` and a generated password on the first boot, so that page never opens.

After deploying:

1. Open the n8n service's public URL.
2. Log in with `N8N_OWNER_EMAIL` and `N8N_OWNER_PASSWORD` from the n8n service's Variables tab.
3. Build a workflow and publish it.

A GitHub Action checks for new stable n8n releases every day and smoke-tests each one before it reaches you. Railway then shows an update notice in your project, and you apply it when it suits you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n Worker | [railhost/n8n-railway](https://github.com/railhost/n8n-railway) (branch: main) | Worker |
| n8n | [railhost/n8n-railway](https://github.com/railhost/n8n-railway) (branch: main) | Web service |
| Redis | `redis:8.2` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `REDIS_URL` | n8n Worker | - | Redis queue that hands executions from the main to the workers. |
| `N8N_PROCESS` | n8n Worker | worker | Runs this service as an n8n worker. Keep it set to worker. |
| `DATABASE_URL` | n8n Worker | - | Postgres for workflows, credentials, executions and binary data. |
| `N8N_WEBHOOK_URL` | n8n Worker | - | The main's public URL, used in links that workflows build, such as Wait node resume URLs. |
| `N8N_ENCRYPTION_KEY` | n8n Worker | - | The main's encryption key, so the worker can read saved credentials. |
| `REDIS_URL` | n8n | - | Redis queue that hands executions from the main to the workers. |
| `DATABASE_URL` | n8n | - | Postgres for workflows, credentials, executions and binary data. |
| `N8N_OWNER_EMAIL` | n8n | - | Login email for the owner account, created on the first boot. Change it to your own email if you like. |
| `N8N_WEBHOOK_URL` | n8n | - | Public URL for webhooks and links. Set it to your own domain if you add one. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts saved credentials. The worker uses the same key. Never change it, or saved credentials become unreadable. |
| `N8N_OWNER_PASSWORD` | n8n | (secret) | Owner password. n8n resets the owner to these values on every start, so change the password here, not in n8n. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/n8n-or-queue-mode-workflow-automation-ma)
