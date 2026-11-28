# Deploy n8n Instagram Automation on Railway

Self-host n8n in queue mode to schedule Instagram posts and alerts.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/n8n-instagram-automation)

## About

![n8n logo](https://devicons.railway.app/n8n?variant=light)

This template runs **n8n**, the workflow automation tool with about 210,000 GitHub stars, as a production-ready stack for Instagram work: scheduling posts from a content calendar, writing AI captions, alerting your team about mentions and comments, and logging engagement to a sheet or CRM. n8n talks to Instagram through Meta's Instagram Graph API, using the built-in Facebook Graph API and HTTP Request nodes, and connects it to 400+ other apps such as Google Drive, Airtable, Slack and OpenAI. The stack uses queue mode: an editor service, a separate worker that runs executions, Redis as the job queue and PostgreSQL for workflows and credentials. n8n Cloud starts at €20/month for 2,500 executions. Here you pay about $10–25/month in Railway usage, with no per-execution or per-contact pricing.

---

Instagram automation usually means three kinds of jobs: scheduled publishing, reacting to events such as comments and mentions, and reporting. All three suit n8n. A Schedule trigger can read tomorrow's posts from Google Sheets or Airtable, fetch images from Drive, ask an AI model for a caption, then publish through the Graph API. A webhook workflow can receive Meta notifications and post them to Slack. A nightly workflow can pull insights and append them to a spreadsheet.

**Why queue mode.** Publishing to Instagram is a two-step call: create a media container, wait until Meta finishes processing it, then publish. Videos and carousels can take a while. In queue mode those waits happen on the worker, so the editor stays responsive and webhooks are answered right away. Add more worker replicas when your volume grows.

**What Instagram needs from you.** The Graph API works only with a professional (Business or Creator) Instagram account linked to a Facebook Page. You create an app in Meta for Developers, add the Instagram permissions you need, such as `instagram_basic` and `instagram_content_publish`, and connect it in n8n. Your app's OAuth redirect and webhook URLs use this deployment's public domain, which `WEBHOOK_URL` is set to.

**Keep the key safe.** The encryption key protects every stored token, including your Meta access token. Don't change it after you save credentials, or n8n can no longer read them.

Typical cost: **~$10–25/month** on Railway for four services at small scale. n8n Cloud Starter is €20/month for 2,500 executions and Pro is €50/month for 10,000. Chat-automation tools like ManyChat bill by active contacts instead.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| n8n | `n8nio/n8n:2.36.8` | Web service |
| n8n-worker | `n8nio/n8n:2.36.8` | Worker |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | n8n | 5678 | Port Railway routes traffic to; matches N8N_PORT (5678). |
| `DB_TYPE` | n8n | postgresdb | Database type; postgresdb is required for queue mode. |
| `N8N_HOST` | n8n | - | Public hostname of the editor, used when n8n builds its own URLs. |
| `N8N_PORT` | n8n | 5678 | Port n8n listens on inside the container. |
| `WEBHOOK_URL` | n8n | - | Public base URL for webhook and OAuth callback URLs (Instagram, Meta and others). |
| `N8N_PROTOCOL` | n8n | https | Protocol for URLs n8n builds; https behind Railway. |
| `N8N_PROXY_HOPS` | n8n | 1 | Number of proxies in front of n8n, so client IPs are read correctly. |
| `EXECUTIONS_MODE` | n8n | queue | queue: the editor puts executions on Redis and workers run them. |
| `N8N_USER_FOLDER` | n8n | /home/node | Folder where n8n keeps its local files and settings. |
| `GENERIC_TIMEZONE` | n8n | Asia/Kolkata | Default timezone for Schedule triggers and date nodes. |
| `DB_POSTGRESDB_HOST` | n8n | - | Postgres private hostname, referenced from the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n | - | Postgres port, referenced from the Postgres service. |
| `DB_POSTGRESDB_USER` | n8n | (secret) | Postgres user, referenced from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n | - | Key that encrypts saved credentials; editor and workers must use the same value. |
| `N8N_EDITOR_BASE_URL` | n8n | - | Public URL of the editor, used in emails and links. |
| `N8N_RUNNERS_ENABLED` | n8n | true | Runs Code node JavaScript in separate task runners. |
| `EXECUTIONS_DATA_PRUNE` | n8n | true | true deletes old execution logs automatically. |
| `QUEUE_BULL_REDIS_HOST` | n8n | - | Redis private hostname for the job queue. |
| `QUEUE_BULL_REDIS_PORT` | n8n | - | Redis port for the job queue. |
| `DB_POSTGRESDB_DATABASE` | n8n | - | Postgres database name, referenced from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n | (secret) | Postgres password, referenced from the Postgres service. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n | 336 | Hours to keep execution logs before pruning (336 = 14 days). |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n | (secret) | Redis password, referenced from the Redis service. |
| `QUEUE_BULL_REDIS_USERNAME` | n8n | (secret) | Redis ACL username, referenced from the Redis service. |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n | true | Exposes /healthz so Railway can check the process. |
| `N8N_CONCURRENCY_PRODUCTION_LIMIT` | n8n | 10 | Maximum production executions run at the same time. |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n | true | Sends test runs from the editor to the workers too. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n | false | false skips the strict permission check on the settings file. |
| `PORT` | n8n-worker | 5678 | Port Railway uses to route traffic to the worker. Keep at 5678. |
| `DB_TYPE` | n8n-worker | postgresdb | Must be postgresdb. Do not use SQLite in queue mode. |
| `N8N_HOST` | n8n-worker | - | Hostname n8n uses when building its own URLs. |
| `N8N_PORT` | n8n-worker | 5678 | Port n8n binds inside the container. Must match PORT. |
| `WEBHOOK_URL` | n8n-worker | - | Public base URL n8n uses for webhook and OAuth callback URLs. |
| `N8N_PROTOCOL` | n8n-worker | https | Protocol for URLs n8n builds; https behind Railway. |
| `N8N_PROXY_HOPS` | n8n-worker | 1 | Number of proxies in front of n8n, so client IPs are read correctly. |
| `EXECUTIONS_MODE` | n8n-worker | queue | queue: the editor puts executions on Redis and workers run them. |
| `N8N_USER_FOLDER` | n8n-worker | /tmp | Folder where n8n keeps its local files and settings. |
| `N8N_WEBHOOK_URL` | n8n-worker | - | Public base URL for webhooks (legacy name of WEBHOOK_URL). |
| `GENERIC_TIMEZONE` | n8n-worker | Asia/Kolkata | Default timezone for Schedule triggers and date nodes. |
| `DB_POSTGRESDB_HOST` | n8n-worker | - | Postgres private hostname, referenced from the Postgres service. |
| `DB_POSTGRESDB_PORT` | n8n-worker | - | Postgres port, referenced from the Postgres service. |
| `DB_POSTGRESDB_USER` | n8n-worker | (secret) | Postgres user, referenced from the Postgres service. |
| `N8N_ENCRYPTION_KEY` | n8n-worker | - | Key that encrypts saved credentials; editor and workers must use the same value. |
| `N8N_EDITOR_BASE_URL` | n8n-worker | - | Public URL of the editor, used in emails and links. |
| `N8N_RUNNERS_ENABLED` | n8n-worker | true | Runs Code node JavaScript in separate task runners. |
| `EXECUTIONS_DATA_PRUNE` | n8n-worker | true | true deletes old execution logs automatically. |
| `QUEUE_BULL_REDIS_HOST` | n8n-worker | - | Redis private hostname for the job queue. |
| `QUEUE_BULL_REDIS_PORT` | n8n-worker | - | Redis port for the job queue. |
| `DB_POSTGRESDB_DATABASE` | n8n-worker | - | Postgres database name, referenced from the Postgres service. |
| `DB_POSTGRESDB_PASSWORD` | n8n-worker | (secret) | Postgres password, referenced from the Postgres service. |
| `EXECUTIONS_DATA_MAX_AGE` | n8n-worker | 336 | Hours to keep execution logs before pruning (336 = 14 days). |
| `QUEUE_BULL_REDIS_PASSWORD` | n8n-worker | (secret) | Redis password, referenced from the Redis service. |
| `QUEUE_BULL_REDIS_USERNAME` | n8n-worker | (secret) | Redis ACL username, referenced from the Redis service. |
| `QUEUE_HEALTH_CHECK_ACTIVE` | n8n-worker | true | Exposes /healthz so Railway can check the process. |
| `OFFLOAD_MANUAL_EXECUTIONS_TO_WORKERS` | n8n-worker | true | Sends test runs from the editor to the workers too. |
| `N8N_ENFORCE_SETTINGS_FILE_PERMISSIONS` | n8n-worker | false | false skips the strict permission check on the settings file. |
| `REDISHOST` | Redis | - | Value for REDISHOST used to configure this service. |
| `REDISPORT` | Redis | 6379 | Redis port on the Railway private network |
| `REDISUSER` | Redis | default | Redis ACL username used in REDIS_URL |
| `REDIS_URL` | Redis | - | Connection string for connecting to redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Value for REDISPASSWORD used to configure this service. |
| `REDIS_PASSWORD` | Redis | (secret) | Value for REDIS_PASSWORD used to configure this service. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/.n8n`
- **Start command:** `n8n worker`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Automation

[View on Railway →](https://railway.com/deploy/n8n-instagram-automation)
