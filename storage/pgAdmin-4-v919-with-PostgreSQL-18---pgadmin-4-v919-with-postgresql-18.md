# Deploy pgAdmin 4 v9.19 with PostgreSQL 18 on Railway

PostgreSQL admin web UI with login, plus a ready Postgres 18 database.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgadmin-4-v919-with-postgresql-18)

## About

pgAdmin 4 is the most widely used open-source administration and development tool for PostgreSQL. This template deploys pgAdmin 4 v9.19 behind its own login, together with a PostgreSQL 18 database that is already registered in pgAdmin, so you can browse tables and run SQL a few minutes after you click deploy.

pgAdmin is a Python web application (Flask on gunicorn) that keeps its own users, saved servers and preferences in a small SQLite database. Hosting it means running the web service on a persistent volume, creating an admin account before anyone else can reach the page, and giving it a network path to your databases. On Railway, pgAdmin reaches any Postgres in the same project over the private network (`{service}.railway.internal`), so database ports do not need to be exposed to the internet. This template pins pgAdmin and Postgres to exact image digests, creates the admin from template variables, pre-registers the bundled Postgres with a password file, and turns off pgAdmin's local mail server and upgrade check.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgAdmin | [baranberkay96/pgadmin-railway](https://github.com/baranberkay96/pgadmin-railway) (branch: main) (root: /services/pgadmin) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18.7@sha256:0abac5c0e29ac4fb1633aa644b4f3beaef29a05b4dc05f93190b5a7fbb0e7089` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | pgAdmin | 5050 | Port pgAdmin listens on (Railway routes the public domain and healthcheck here). |
| `PRELOAD_PG_DB` | pgAdmin | - | Maintenance database of the pre-registered Postgres. |
| `PRELOAD_PG_HOST` | pgAdmin | - | Postgres host pre-registered on the first start. Empty = no pre-registered server. |
| `PRELOAD_PG_NAME` | pgAdmin | Railway Postgres | Name of the pre-registered server in the pgAdmin tree (first start only). |
| `PRELOAD_PG_PORT` | pgAdmin | - | Port of the pre-registered Postgres. |
| `PRELOAD_PG_USER` | pgAdmin | (secret) | User of the pre-registered Postgres. |
| `GUNICORN_THREADS` | pgAdmin | 25 | Request threads in pgAdmin's single gunicorn worker. |
| `PRELOAD_PG_SSLMODE` | pgAdmin | prefer | libpq sslmode for the pre-registered server (disable, prefer, require, ...). |
| `PGADMIN_RESET_ADMIN` | pgAdmin | false | true = at the next start, set the admin password from PGADMIN_DEFAULT_PASSWORD and unlock the account. Set back to false afterwards. |
| `PRELOAD_PG_PASSWORD` | pgAdmin | (secret) | Password of the pre-registered Postgres (written to a .pgpass file in pgAdmin's storage, refreshed at every start). |
| `PGADMIN_DEFAULT_EMAIL` | pgAdmin | - | Required. Your login e-mail for the pgAdmin admin account (used on the first start only). |
| `PGADMIN_DISABLE_POSTFIX` | pgAdmin | true | Do not start the image's local Postfix (Railway blocks SMTP below Pro). |
| `PGADMIN_DEFAULT_PASSWORD` | pgAdmin | (secret) | Admin password, 8-128 characters (generated). Used on the first start, or with PGADMIN_RESET_ADMIN=true. |
| `PGADMIN_CONFIG_MAX_LOGIN_ATTEMPTS` | pgAdmin | (secret) | Failed logins before an account is locked (unlock with PGADMIN_RESET_ADMIN=true). |
| `PGADMIN_CONFIG_SESSION_COOKIE_SECURE` | pgAdmin | True | Send the session cookie over HTTPS only (Railway domains are HTTPS). |
| `PGADMIN_CONFIG_UPGRADE_CHECK_ENABLED` | pgAdmin | False | pgAdmin's online upgrade check (False: no calls to pgadmin.org). |
| `POSTGRES_DB` | Postgres | railway | Default database created when the image first starts. |
| `DATABASE_URL` | Postgres | - | Private connection URL for other services in this project. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created when the image first starts. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password (generated). |

## Configuration

- **Healthcheck:** `/misc/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/pgadmin`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Storage · **Tags:** pgadmin, postgresql, postgres, database, admin · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/pgadmin-4-v919-with-postgresql-18)
