# Deploy Zulip on Railway

Open-source team chat with topics, a Slack alternative, owner made on boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zulip-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/zulip-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=zulip)

[Zulip](https://github.com/zulip/zulip) is an open-source team chat that organizes every conversation into channels and topics, so a team can follow many discussions at once and catch up on what it missed without scrolling one long stream: a Slack alternative with search, threads that stay readable, video-call links, bots and integrations, and apps for desktop and mobile. This template runs the official Zulip server image, pinned to a release, with Postgres, RabbitMQ, Redis and Memcached, and creates your organization and its owner on the first boot.

- **Yours from the first second.** The organization and its owner are created from `ZULIP_ADMIN_EMAIL` and the generated `ZULIP_ADMIN_PASSWORD` before the public port opens. Nobody else can create an organization (Zulip's realm creation stays closed) and new members need an invitation from you.
- **The stack upstream runs.** Zulip (Django, Tornado for real-time events, nginx and the queue workers, in the official image), Postgres with Zulip's search dictionaries, RabbitMQ for the queues, Redis for rate limits and Memcached for the cache. Uploads and Zulip's own generated keys sit on a volume; messages, users and settings are in Postgres; everything survives redeploys and upgrades.
- **Secrets generated.** The Django secret key and the Postgres, RabbitMQ, Redis and Memcached passwords are generated at deploy.
- **A clear page instead of a crash loop.** If a variable is malformed, a backing service is unreachable, or the Zulip service has too little memory, it shows a page that says what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Memcached | `memcached:1.6.46-alpine` | Database |
| Postgres | [two-workspaces/zulip](https://github.com/two-workspaces/zulip) (root: /postgres) | Database |
| Zulip | [two-workspaces/zulip](https://github.com/two-workspaces/zulip) (root: /zulip) | Web service |
| RabbitMQ | `rabbitmq:4.2.9-alpine` | Database |
| Redis | `redis:8.12.2-alpine` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `SASL_CONF_PATH` | Memcached | /tmp/memcached.conf | SASL config written at start; leave as is. |
| `MEMCACHED_PASSWORD` | Memcached | (secret) | SASL password, generated. |
| `MEMCACHED_SASL_PWDB` | Memcached | /tmp/memcached-sasl-db | SASL password file written at start; leave as is. |
| `POSTGRES_DB` | Postgres | zulip | Database Zulip uses. |
| `DATABASE_URL` | Postgres | - | Connection URL on the private network. |
| `POSTGRES_USER` | Postgres | (secret) | Database user Zulip connects as. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to the database, generated. |
| `PORT` | Zulip | 80 | Port Zulip's nginx listens on; leave it at 80. |
| `ZULIP_ORG_NAME` | Zulip | Zulip | Name of the organization created on the first boot; rename it later in Organization settings. |
| `LOADBALANCER_IPS` | Zulip | 100.64.0.0/10 | Railway's edge, trusted for the client address and https; leave as is. |
| `ZULIP_ADMIN_NAME` | Zulip | Owner | Display name of the owner. |
| `ZULIP_ADMIN_EMAIL` | Zulip | admin@example.com | Login email of the organization owner, created on the first boot only. |
| `SECRETS_secret_key` | Zulip | (secret) | Django secret key, generated. Changing it signs everyone out. |
| `SETTING_EMAIL_HOST` | Zulip | - | SMTP host for invitations, password resets and notifications. Railway opens outbound SMTP on the Pro plan only. |
| `SETTING_EMAIL_PORT` | Zulip | 587 | SMTP port. |
| `SETTING_REDIS_HOST` | Zulip | - | Redis host; leave as is. |
| `AUTO_BACKUP_ENABLED` | Zulip | false | true writes a nightly pg_dump to the volume (it is never pruned, so watch the volume size). |
| `ZULIP_EMAIL_GATEWAY` | Zulip | false | true starts Zulip's incoming email server (port 25) for posting by email; it needs a TCP proxy and ~0.25 GB. |
| `ZULIP_ADMIN_PASSWORD` | Zulip | (secret) | Password of the owner (12+ characters), set on the first boot only: change it in Personal settings afterwards. |
| `SETTING_EMAIL_USE_TLS` | Zulip | True | STARTTLS on the SMTP connection. |
| `SETTING_EXTERNAL_HOST` | Zulip | - | Public host name without https://. On a custom domain, set it to that domain and redeploy. |
| `SETTING_RABBITMQ_HOST` | Zulip | - | RabbitMQ host; leave as is. |
| `SECRETS_email_password` | Zulip | (secret) | SMTP password. |
| `SECRETS_redis_password` | Zulip | (secret) | Wired to the bundled Redis; leave as is. |
| `SETTING_EMAIL_HOST_USER` | Zulip | (secret) | SMTP user. |
| `SECRETS_postgres_password` | Zulip | (secret) | Wired to the bundled Postgres; leave as is. |
| `SECRETS_rabbitmq_password` | Zulip | (secret) | Wired to the bundled RabbitMQ; leave as is. |
| `SECRETS_memcached_password` | Zulip | (secret) | Wired to the bundled Memcached; leave as is. |
| `SETTING_MEMCACHED_LOCATION` | Zulip | - | Memcached host:port; leave as is. |
| `SETTING_ZULIP_ADMINISTRATOR` | Zulip | - | Server administrator address Zulip shows in error pages and emails. |
| `SETTING_REMOTE_POSTGRES_HOST` | Zulip | - | Postgres host; leave as is. |
| `SETTING_REMOTE_POSTGRES_SSLMODE` | Zulip | prefer | Postgres TLS mode on the private network; leave as is. |
| `CONFIG_postgresql__database_name` | Zulip | - | Postgres database; leave as is. |
| `CONFIG_postgresql__database_user` | Zulip | (secret) | Postgres user; leave as is. |
| `CONFIG_application_server__uwsgi_processes` | Zulip | 2 | Django worker processes (about 120 MB each). Raise for a big team. |
| `CONFIG_application_server__queue_workers_multiprocess` | Zulip | false | false runs Zulip's ~20 queue workers as threads in one process (saves about 1 GB). true for large installs with 4 GB+. |
| `RABBITMQ_DEFAULT_PASS` | RabbitMQ | - | Password, generated. |
| `RABBITMQ_DEFAULT_USER` | RabbitMQ | (secret) | User Zulip connects as; leave as is. |
| `RABBITMQ_SERVER_ADDITIONAL_ERL_ARGS` | RabbitMQ | +S 2:2 +sbwt none +sbwtdcpu none +sbwtdio none | Two Erlang schedulers without busy-waiting, so an idle queue doesn't burn CPU; leave as is. |
| `REDIS_PASSWORD` | Redis | (secret) | Password, generated. |

## Configuration

- **Start command:** `/bin/sh -c 'echo "mech_list: plain" > "$SASL_CONF_PATH" && printf "zulip@localhost:%s\nzulip@%s:%s\n" "$MEMCACHED_PASSWORD" "$(hostname)" "$MEMCACHED_PASSWORD" > "$MEMCACHED_SASL_PWDB" && exec memcached -S -m 64'`
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`
- **Start command:** `/bin/sh -c 'printf "default_user = %s\ndefault_pass = %s\n" "$RABBITMQ_DEFAULT_USER" "$RABBITMQ_DEFAULT_PASS" > /etc/rabbitmq/conf.d/90-railway.conf && exec docker-entrypoint.sh rabbitmq-server'`
- **Start command:** `/bin/sh -c 'exec docker-entrypoint.sh redis-server --requirepass "$REDIS_PASSWORD" --save "" --appendonly no'`

**Category:** Other · **Languages:** Shell, Python, Dockerfile

[View on Railway →](https://railway.com/deploy/zulip-server)
