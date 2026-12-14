# Deploy N8N on Railway

Self-host n8n w/ workers. Automate with 400+ integrations, 7k+ templates.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-on-railway)

## About

**n8n on Railway** is a scalable, production-ready setup that deploys **n8n** with **PostgreSQL** and **Redis** with one click. Designed for reliability, flexibility, and performance, this template gives you a complete automation environment in minutes — ideal for both developers and teams running workflows at scale.

This setup combines **n8n**, **PostgreSQL**, and **Redis** into a fully managed, distributed environment optimized for production use.

- **PostgreSQL** handles workflow data and logs.  
- **Redis** powers the job queue system for distributed executions.  
- **n8n** runs in queue mode with separate worker and UI nodes for scalability and fault tolerance.

This setup comes fully pre-configured — just click **Deploy** and your **n8n** instance deploys instantly on Railway. No linking, no setup, no extra steps.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| worker | `n8nio/n8n:3.5.6` | Worker |
| Redis | `redis:8.2` | Database |
| main | `n8nio/n8n:3.5.6` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | worker | 5678 | Port on which the n8n service listens (typically 5678). |
| `DB_TYPE` | worker | postgresdb | Specifies the type of database used by n8n — here it’s postgresdb. |
| `NODE_OPTIONS` | worker | --max-old-space-size=4096 | Configures Node.js memory usage. |
| `EXECUTIONS_MODE` | worker | queue | Determines how workflows are processed. queue enables distributed execution using Redis. |
| `N8N_WEBHOOK_URL` | worker | - | Public URL endpoint for receiving external webhook triggers through Railway’s public domain. |
| `GENERIC_TIMEZONE` | worker | - | Follow main's timezone |
| `DB_POSTGRESDB_HOST` | worker | - | Host address of the PostgreSQL database connected to n8n. |
| `DB_POSTGRESDB_PORT` | worker | - | Port number where PostgreSQL is running — usually 5432. |
| `DB_POSTGRESDB_USER` | worker | (secret) | Username used by n8n to authenticate with PostgreSQL. |
| `N8N_ENCRYPTION_KEY` | worker | - | Secret key used to encrypt sensitive credentials stored in the n8n database. |
| `N8N_LISTEN_ADDRESS` | worker | :: | Defines which network interfaces n8n binds to — :: allows both IPv4 and IPv6. |
| `QUEUE_BULL_REDIS_HOST` | worker | - | Redis host address used by n8n for managing job queues in queue mode. |
| `QUEUE_BULL_REDIS_PORT` | worker | - | Redis port number — typically 6379. |
| `DB_POSTGRESDB_DATABASE` | worker | - | The name of the PostgreSQL database that stores n8n’s workflow and execution data. |
| `DB_POSTGRESDB_PASSWORD` | worker | (secret) | Password for authenticating the PostgreSQL connection. |
| `QUEUE_BULL_REDIS_PASSWORD` | worker | (secret) | Password used to connect securely to Redis. |
| `QUEUE_BULL_REDIS_USERNAME` | worker | (secret) | Username used for authenticating Redis connections (if required). |
| `QUEUE_HEALTH_CHECK_ACTIVE` | worker | true | without it the worker serves no health endpoint |
| `QUEUE_BULL_REDIS_DUALSTACK` | worker | true | Enables dual IPv4 and IPv6 support for Redis connections. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | worker | true | Ensures configuration files have strict permissions for improved security in production environments. |
| `REDISHOST` | Redis | - | The private domain address of your Redis instance — used for internal service communication within Railway. |
| `REDISPORT` | Redis | 6379 | The port on which Redis is running — typically 6379. |
| `REDISUSER` | Redis | default | The username used for authenticating connections to Redis. |
| `REDIS_URL` | Redis | - | The full connection URL for Redis, usually combining host, port, and authentication details. |
| `REDISPASSWORD` | Redis | (secret) | Alias for the Redis password. |
| `REDIS_PASSWORD` | Redis | (secret) | Securely generated password (using Railway’s secret() helper) used to authenticate Redis connections. |
| `PORT` | main | 5678 | Port on which the n8n service listens (typically 5678). |
| `DB_TYPE` | main | postgresdb | Specifies the type of database used by n8n — here it’s postgresdb. |
| `N8N_PORT` | main | 5678 | Internal port for n8n’s web interface and API (usually same as PORT). |
| `NODE_OPTIONS` | main | --max-old-space-size=2048 | Configures Node.js memory usage — This config (2048) allows n8n to use up to 2 GB of memory. |
| `N8N_PROXY_HOPS` | main | 2 | Proxies in front of n8n; 2 on Railway so rate limits see the real client |
| `EXECUTIONS_MODE` | main | queue | Determines how workflows are processed. queue enables distributed execution using Redis. |
| `N8N_WEBHOOK_URL` | main | - | Public URL endpoint for receiving external webhook triggers through Railway’s public domain. |
| `GENERIC_TIMEZONE` | main | UTC | n8n otherwise schedules in America/New_York |
| `DB_POSTGRESDB_HOST` | main | - | Host address of the PostgreSQL database connected to n8n. |
| `DB_POSTGRESDB_PORT` | main | - | Port number where PostgreSQL is running — usually 5432. |
| `DB_POSTGRESDB_USER` | main | (secret) | Username used by n8n to authenticate with PostgreSQL. |
| `N8N_ENCRYPTION_KEY` | main | - | Secret key used to encrypt sensitive credentials stored in the n8n database. |
| `N8N_LISTEN_ADDRESS` | main | :: | Defines which network interfaces n8n binds to — :: allows both IPv4 and IPv6. |
| `N8N_EDITOR_BASE_URL` | main | - | Base URL where the n8n editor (web UI) is accessible. |
| `EXECUTIONS_DATA_PRUNE` | main | true | Automatically deletes old workflow execution logs to save storage space. |
| `QUEUE_BULL_REDIS_HOST` | main | - | Redis host address used by n8n for managing job queues in queue mode. |
| `QUEUE_BULL_REDIS_PORT` | main | - | Redis port number — typically 6379. |
| `DB_POSTGRESDB_DATABASE` | main | - | The name of the PostgreSQL database that stores n8n’s workflow and execution data. |
| `DB_POSTGRESDB_PASSWORD` | main | (secret) | Password for authenticating the PostgreSQL connection. |
| `QUEUE_BULL_REDIS_PASSWORD` | main | (secret) | Password used to connect securely to Redis. |
| `QUEUE_BULL_REDIS_USERNAME` | main | (secret) | Username used for authenticating Redis connections (if required). |
| `QUEUE_BULL_REDIS_DUALSTACK` | main | true | Enables dual IPv4 and IPv6 support for Redis connections. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | main | true | Ensures configuration files have strict permissions for improved security in production environments. |
| `POSTGRES_DB` | Postgres | railway | The name of the default database created during initialization |
| `DATABASE_URL` | Postgres | - | The full connection string to connect to Postgres |
| `POSTGRES_USER` | Postgres | (secret) | The username of the Postgres superuser account created when the container starts |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated secure 32-character password for the Postgres instance |

## Configuration

- **Start command:** `tini -s -- /docker-entrypoint.sh worker`
- **Healthcheck:** `/healthz/readiness`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `tini -s -- /docker-entrypoint.sh`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-on-railway)
