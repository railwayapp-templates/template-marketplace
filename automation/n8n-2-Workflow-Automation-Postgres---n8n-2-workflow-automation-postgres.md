# Deploy n8n 2 Workflow Automation (Postgres) on Railway

Simple, low-cost n8n with Postgres, secure owner login and pinned version.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-2-workflow-automation-postgres)

## About

n8n is a fair-code workflow automation platform with a visual editor, 400+ integrations, webhooks and AI agent nodes. This community template runs one n8n 2.47.7 service with Postgres: the simple, low-cost setup most projects need, with the owner account created for you so nobody can claim your instance first.

Most n8n templates either leave the setup page open (the first visitor becomes the owner) or ship a full queue-mode stack you may not need yet. This one is deliberately small: a single n8n process that runs the editor, triggers, webhooks and JavaScript Code nodes, and a Postgres database that keeps workflows, credentials, executions and uploaded files. The n8n version is pinned by tag and digest, the owner login is generated at deploy, old executions are pruned so the database stays small, and n8n waits for Postgres on a cold start instead of crash-looping. Measured on Railway: about 0.5 GB of RAM for n8n and 0.1 GB for Postgres at idle.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| n8n | [baranberkay96/n8n-railway](https://github.com/baranberkay96/n8n-railway) (branch: main) (root: /services/n8n) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | n8n | 5678 | Port n8n listens on and Railway health-checks. |
| `DB_TYPE` | n8n | postgresdb | Database type. |
| `N8N_LOG_LEVEL` | n8n | info | Log level (error, warn, info, debug). |
| `N8N_PROXY_HOPS` | n8n | 1 | Railway's edge proxy sits in front of n8n (client IPs, secure cookies). |
| `N8N_WEBHOOK_URL` | n8n | - | Public base for webhook, form and chat URLs. Change it when you add a custom domain. |
| `GENERIC_TIMEZONE` | n8n | Etc/UTC | Timezone for Schedule triggers and Code nodes, e.g. Europe/Istanbul (invalid values fall back to Etc/UTC). |
| `N8N_RUNNERS_MODE` | n8n | internal | Code nodes run in a JavaScript task runner inside this service. |
| `DB_POSTGRESDB_HOST` | n8n | - | Postgres private host. |
| `DB_POSTGRESDB_PORT` | n8n | - | Postgres port. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Encrypts saved credentials. Never change it after the first boot and keep a copy: a database restore needs it. |
| `N8N_LISTEN_ADDRESS` | n8n | :: | Listen on IPv4 and IPv6. |
| `N8N_OWNER_PASSWORD` | n8n | (secret) | Owner login password, generated at deploy (8-72 characters). Hashed at boot; change it here and redeploy to rotate it. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public editor URL (OAuth callbacks, links). Change it when you add a custom domain. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | Delete old execution data automatically (keeps Postgres small). |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 168 | Keep executions for this many hours (168 = 7 days). |
| `N8N_DIAGNOSTICS_ENABLED` | n8n | false | No anonymous telemetry to n8n. |
| `N8N_INSTANCE_OWNER_EMAIL` | n8n | admin@example.com | Owner login email. Put your own address here (an invalid value falls back to admin@example.com). |
| `N8N_RUNNERS_TASK_TIMEOUT` | n8n | 300 | Seconds a Code node may run (n8n's current default, set explicitly). |
| `N8N_HIRING_BANNER_ENABLED` | n8n | false | No hiring banner in the logs. |
| `N8N_PERSONALIZATION_ENABLED` | n8n | false | Skip the onboarding survey. |
| `N8N_DEFAULT_BINARY_DATA_MODE` | n8n | database | Store files that workflows handle in Postgres, so they survive redeploys (this service has no volume). |
| `N8N_INSTANCE_OWNER_LAST_NAME` | n8n | Owner | Owner last name shown in n8n (max 32 characters). |
| `N8N_GRACEFUL_SHUTDOWN_TIMEOUT` | n8n | 30 | Seconds n8n gets to finish running executions on redeploy. |
| `N8N_INSTANCE_OWNER_FIRST_NAME` | n8n | Instance | Owner first name shown in n8n (max 32 characters). |
| `N8N_REINSTALL_MISSING_PACKAGES` | n8n | true | Reinstall community nodes on boot (this service has no volume). |
| `N8N_USER_MANAGEMENT_JWT_SECRET` | n8n | (secret) | Signs login sessions. |
| `EXECUTIONS_DATA_PRUNE_MAX_COUNT` | n8n | 10000 | Keep at most this many executions (0 = no limit). |
| `N8N_UNVERIFIED_PACKAGES_ENABLED` | n8n | true | Allow community nodes that n8n has not verified (n8n's current default, set explicitly). |
| `N8N_INSTANCE_OWNER_MANAGED_BY_ENV` | n8n | true | true: n8n creates/updates the owner from these variables before it serves anything, so no public setup page. Profile and password are then changed here, not in the UI. |
| `N8N_COMPRESSION_NODE_MAX_ZIP_ENTRIES` | n8n | 1000 | Compression node: max files per archive (n8n's announced future default). |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n | true | Strict permissions on n8n's settings file. |
| `N8N_COMPRESSION_NODE_MAX_DECOMPRESSED_SIZE_BYTES` | n8n | 268435456 | Compression node: max unzipped size (256 MiB, n8n's announced future default; protects memory). |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/healthz/readiness`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Tags:** n8n, automation, workflow-automation, no-code, ai-agents · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/n8n-2-workflow-automation-postgres)
