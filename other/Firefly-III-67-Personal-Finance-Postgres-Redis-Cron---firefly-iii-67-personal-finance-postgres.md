# Deploy Firefly III 6.7 (Personal Finance, Postgres, Redis, Cron) on Railway

Self-hosted personal finance manager with budgets, rules and daily cron.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/firefly-iii-67-personal-finance-postgres)

## About

Firefly III is a free, open-source personal finance manager: accounts, budgets, categories, bills, piggy banks, rules and reports, built on double-entry bookkeeping. This template runs it on Railway with Postgres, Redis, a daily cron job and an owner account that is created for you before the app goes online.

Firefly III is a Laravel (PHP) application. A production setup needs a database, a persistent storage folder (attachments, OAuth keys for the API), a cache and session store, and a daily call to its cron endpoint that creates recurring transactions, sends bill reminders and refreshes exchange rates. A fresh install lets the first visitor register and become the administrator. This community template pins the official 6.7.9 image, stores data in Postgres, sessions and cache in Redis, keeps the whole `storage` folder on a volume (so API tokens survive redeploys), runs the cron job daily, and creates the owner from your email and a generated password before nginx starts. Firefly III's single-user mode then keeps registration closed.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.6@sha256:4fc833b43d2aaf6ecc9b18615f5533602b723a32d0e2efe2dae8ca0f7217c863` | Database |
| Cron | `alpine:3.24.4@sha256:f59abe656b692d901e184be3445e084786602108599d2a51d229c0f5a48c71bf` | Worker |
| Redis | `redis:8.2.11@sha256:b0b01167ff47bc3868e56a967895a26be4230891a1f42a78ab61cdd227accc8d` | Database |
| Firefly III | [baranberkay96/firefly-iii-railway](https://github.com/baranberkay96/firefly-iii-railway) (branch: main) (root: /services/firefly) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | Private connection URL (Firefly III uses the PG* variables). |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `FIREFLY_URL` | Cron | - | Firefly III on the private network. |
| `STATIC_CRON_TOKEN` | Cron | (secret) | Cron token of the Firefly III service. |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service. |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on. |
| `REDISUSER` | Redis | default | Username for authenticating with Redis. |
| `REDIS_URL` | Redis | - | Private connection URL (Firefly III uses the REDIS* variables). |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD. |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis. |
| `TZ` | Firefly III | UTC | Time zone (for example Europe/Berlin). |
| `PORT` | Firefly III | 8080 | Port nginx listens on; the public domain points here. |
| `APP_ENV` | Firefly III | production | Laravel environment. |
| `APP_KEY` | Firefly III | - | Encryption key, exactly 32 characters. Never change it after the first start. |
| `APP_URL` | Firefly III | - | Public URL of Firefly III. Change it when you add a custom domain. |
| `DB_HOST` | Firefly III | - | Postgres host (private network). |
| `DB_PORT` | Firefly III | - | Postgres port. |
| `REDIS_DB` | Firefly III | 0 | Redis database for sessions. |
| `APP_DEBUG` | Firefly III | false | Never enable on a public server. |
| `MAIL_FROM` | Firefly III | - | Sender address for Firefly III mails. |
| `REDIS_HOST` | Firefly III | - | Redis host (private network). |
| `REDIS_PORT` | Firefly III | - | Redis port. |
| `SITE_OWNER` | Firefly III | - | Address that receives Firefly III's admin notifications. |
| `CACHE_STORE` | Firefly III | redis | Cache backend. |
| `DB_DATABASE` | Firefly III | - | Postgres database. |
| `DB_PASSWORD` | Firefly III | (secret) | Postgres password. |
| `DB_USERNAME` | Firefly III | (secret) | Postgres user. |
| `LOG_CHANNEL` | Firefly III | stdout | Logs go to Railway's log view instead of files on the volume. |
| `MAIL_MAILER` | Firefly III | log | Mail transport: log, or an HTTP API (mailgun, mailersend, mandrill, sparkpost); smtp needs Railway Pro. |
| `APP_LOG_LEVEL` | Firefly III | notice | Log level. |
| `COOKIE_SECURE` | Firefly III | true | Send cookies over HTTPS only. |
| `DB_CONNECTION` | Firefly III | pgsql | Database driver. |
| `DEFAULT_LOCALE` | Firefly III | equal | Number/date locale; 'equal' follows the language. |
| `PGSQL_SSL_MODE` | Firefly III | prefer | TLS mode for Postgres on the private network. |
| `REDIS_CACHE_DB` | Firefly III | 1 | Redis database for the cache. |
| `REDIS_PASSWORD` | Firefly III | (secret) | Redis password. |
| `REDIS_USERNAME` | Firefly III | (secret) | Redis user. |
| `SESSION_DRIVER` | Firefly III | redis | Session backend (sessions survive redeploys). |
| `COOKIE_SAMESITE` | Firefly III | lax | SameSite cookie policy. |
| `TRUSTED_PROXIES` | Firefly III | ** | Trust Railway's edge proxy for HTTPS and client IPs. |
| `DEFAULT_LANGUAGE` | Firefly III | en_US | Default interface language. |
| `DKR_CHECK_SQLITE` | Firefly III | false | Skip the image's SQLite check (this template uses Postgres). |
| `PHP_MEMORY_LIMIT` | Firefly III | 512M | PHP memory limit (large imports and reports need more than the default). |
| `STATIC_CRON_TOKEN` | Firefly III | (secret) | 32-character token the Cron service uses to call /api/v1/cron. |
| `FIREFLY_OWNER_EMAIL` | Firefly III | - | Email you log in with; the owner account is created with it on the first start. |
| `FIREFLY_OWNER_PASSWORD` | Firefly III | (secret) | Owner password (16-128 chars), applied at every start: change it here, not in the app. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c 'echo "railway-cron: running Firefly III jobs"; wget -q -T 900 -O /tmp/out "$FIREFLY_URL/api/v1/cron/$STATIC_CRON_TOKEN"; rc=$?; cat /tmp/out; echo; echo "railway-cron: finished with exit code $rc"; exit $rc'`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/www/html/storage`

**Category:** Other · **Tags:** firefly-iii, personal-finance, budgeting, double-entry, money-management · **Languages:** PHP, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/firefly-iii-67-personal-finance-postgres)
