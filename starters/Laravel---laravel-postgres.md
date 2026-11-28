# Deploy Laravel on Railway

Deploy a Laravel PHP app with PostgreSQL and HTTPS in one click.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/laravel-postgres)

## About

![Laravel logo](https://raw.githubusercontent.com/laravel/art/master/logo-lockup/5%20SVG/2%20CMYK/1%20Full%20Color/laravel-logolockup-cmyk-red.svg)

Laravel is the most popular PHP framework, with **34,000+ GitHub stars** on its core: routing, Eloquent ORM, queues, auth scaffolding and Blade templates. This template deploys a Laravel app with a PostgreSQL database and HTTPS on Railway in a few minutes. Heroku's always-on dyno plus database starts at $12/month — a small Laravel app on Railway typically runs for $3–8/month.

---

Production Laravel needs PHP-FPM or a PHP server, a web server, a database, an `APP_KEY`, built frontend assets, migrations and somewhere for sessions and queues. On a VPS that's Nginx, PHP-FPM, Composer, Node and Supervisor to manage.

On Railway, Railpack installs Composer and Node dependencies, builds Vite assets and serves the app, while Postgres runs alongside it. Using the database driver for sessions, cache and queues means no extra Redis service to start with.

**Two settings to change before launch.** `APP_DEBUG` is `true`, which shows stack traces to visitors — set it to `false`. And `DB_URL` points at Postgres's public URL; switch it to `${{Postgres.DATABASE_URL}}` to keep database traffic on Railway's private network. The starter uses Laravel 11; plan an upgrade to the current major release.

Typical cost: **~$3–8/month** on Railway for the app and database. Heroku's Basic dyno is $7 plus $5 for the smallest Postgres.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| laravel | [railwayapp-templates/laravel](https://github.com/railwayapp-templates/laravel) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:latest` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `DB_URL` | laravel | - | Postgres connection URL from the Postgres service. |
| `APP_KEY` | laravel | - | Laravel encryption key. Generated; never change it once in use. |
| `DB_HOST` | laravel | - | Postgres host from the Postgres service. |
| `DB_PORT` | laravel | - | Postgres port from the Postgres service. |
| `APP_NAME` | laravel | Laravel | Application name shown in titles and emails. |
| `APP_DEBUG` | laravel | true | Show detailed error pages. Set false in production. |
| `LOG_LEVEL` | laravel | debug | Minimum log level (debug, info, warning, error). |
| `LOG_STACK` | laravel | single | Channels used by the stack log channel. |
| `MAIL_HOST` | laravel | 127.0.0.1 | SMTP host for outgoing mail. |
| `MAIL_PORT` | laravel | 2525 | SMTP port for outgoing mail. |
| `APP_LOCALE` | laravel | en | Default application language. |
| `REDIS_HOST` | laravel | 127.0.0.1 | Redis host (only used if you switch drivers to Redis). |
| `REDIS_PORT` | laravel | 6379 | Redis port (only used with Redis drivers). |
| `CACHE_STORE` | laravel | database | Cache backend (database by default). |
| `DB_DATABASE` | laravel | - | Postgres database name from the Postgres service. |
| `DB_PASSWORD` | laravel | (secret) | Postgres password from the Postgres service. |
| `DB_USERNAME` | laravel | (secret) | Postgres user from the Postgres service. |
| `LOG_CHANNEL` | laravel | errorlog | Where logs are written (errorlog shows them in Railway logs). |
| `MAIL_MAILER` | laravel | log | Mail driver (log writes emails to the log until configured). |
| `CACHE_PREFIX` | laravel | laravel_ | Prefix added to cache keys. |
| `REDIS_CLIENT` | laravel | phpredis | Redis client library (phpredis). |
| `SESSION_PATH` | laravel | / | Cookie path for the session cookie. |
| `BCRYPT_ROUNDS` | laravel | 12 | Password hashing cost. |
| `DB_CONNECTION` | laravel | pgsql | Database driver (pgsql for Postgres). |
| `MAIL_PASSWORD` | laravel | (secret) | SMTP password. |
| `MAIL_USERNAME` | laravel | (secret) | SMTP username. |
| `VITE_APP_NAME` | laravel | ${APP_NAME} | App name exposed to the Vite frontend build. |
| `MAIL_FROM_NAME` | laravel | ${APP_NAME} | Sender name on outgoing emails. |
| `MEMCACHED_HOST` | laravel | 127.0.0.1 | Memcached host (only used with the memcached driver). |
| `REDIS_PASSWORD` | laravel | (secret) | Redis password (only used with Redis drivers). |
| `SESSION_DOMAIN` | laravel | null | Cookie domain for sessions (null = current domain). |
| `SESSION_DRIVER` | laravel | database | Session storage backend (database by default). |
| `FILESYSTEM_DISK` | laravel | local | Default filesystem disk for uploads. |
| `MAIL_ENCRYPTION` | laravel | null | SMTP encryption (tls, ssl or null). |
| `SESSION_ENCRYPT` | laravel | false | Encrypt session data at rest. |
| `APP_FAKER_LOCALE` | laravel | en_US | Locale used by Faker for test data. |
| `QUEUE_CONNECTION` | laravel | database | Queue backend (database by default). |
| `SESSION_LIFETIME` | laravel | 120 | Minutes before an idle session expires. |
| `MAIL_FROM_ADDRESS` | laravel | hello@example.com | Sender address on outgoing emails. |
| `APP_FALLBACK_LOCALE` | laravel | en | Language used when a translation is missing. |
| `BROADCAST_CONNECTION` | laravel | log | Broadcasting driver for real-time events. |
| `APP_MAINTENANCE_DRIVER` | laravel | file | How maintenance mode is stored (file). |
| `LOG_DEPRECATIONS_CHANNEL` | laravel | null | Channel for PHP and Laravel deprecation warnings. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`

**Category:** Starters · **Tags:** php · **Languages:** PHP, Blade, JavaScript

[View on Railway →](https://railway.com/deploy/laravel-postgres)
