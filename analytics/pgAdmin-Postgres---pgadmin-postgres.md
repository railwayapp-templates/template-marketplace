# Deploy pgAdmin + Postgres on Railway

pgAdmin with a fresh PostgreSQL database, connected and ready to use.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/pgadmin-postgres)

## About

pgAdmin is an open-source web interface for managing PostgreSQL. This template deploys it with a new PostgreSQL database and connects the two for you.

The template runs the official pgAdmin image next to Railway's standard Postgres service. pgAdmin has a public domain. The database has no public address, and pgAdmin reaches it over Railway's private network. Each service keeps its data on its own volume.

Already have a database? Use the [original pgAdmin template](https://railway.com/deploy/h1EXJT?referralCode=alphasec), which deploys pgAdmin on its own.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| pgadmin | `dpage/pgadmin4:9` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Database created on first start. |
| `DATABASE_URL` | Postgres | - | Connection URL for other services in the project. |
| `POSTGRES_USER` | Postgres | (secret) | Postgres user created on first start. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password for the Postgres user. |
| `PORT` | pgadmin | 5050 | Port Railway routes traffic and healthchecks to. |
| `PG_HOST` | pgadmin | - | Private hostname of the Postgres service. |
| `PG_PORT` | pgadmin | - | Postgres port. |
| `PG_USER` | pgadmin | (secret) | Postgres user pgAdmin connects as. |
| `PGPASS_FILE` | pgadmin | /tmp/pgpass | Password file written by the start command and imported on first start. |
| `PG_DATABASE` | pgadmin | - | Database pgAdmin connects to first. |
| `PG_PASSWORD` | pgadmin | (secret) | Postgres password, written to the password file. |
| `PGADMIN_LISTEN_PORT` | pgadmin | 5050 | Port pgAdmin listens on. |
| `PGADMIN_DEFAULT_EMAIL` | pgadmin | - | Email address you will sign in to pgAdmin with. |
| `PGADMIN_LISTEN_ADDRESS` | pgadmin | 0.0.0.0 | Address pgAdmin listens on. |
| `PGADMIN_DISABLE_POSTFIX` | pgadmin | True | Turns off the built-in Postfix mail server. |
| `PGADMIN_DEFAULT_PASSWORD` | pgadmin | (secret) | Generated pgAdmin login password. Copy it from this tab to sign in. |
| `PGADMIN_SERVER_JSON_FILE` | pgadmin | /tmp/servers.json | Server list written by the start command and imported on first start. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `sh -c 'printf "{\"Servers\":{\"1\":{\"Name\":\"Railway Postgres\",\"Group\":\"Servers\",\"Host\":\"%s\",\"Port\":%s,\"MaintenanceDB\":\"%s\",\"Username\":\"%s\",\"ConnectionParameters\":{\"sslmode\":\"prefer\",\"passfile\":\"/.pgpass\"}}}}" "$PG_HOST" "$PG_PORT" "$PG_DATABASE" "$PG_USER" > /tmp/servers.json && (umask 077; printf "%s:%s:*:%s:%s\n" "$PG_HOST" "$PG_PORT" "$PG_USER" "$PG_PASSWORD" > /tmp/pgpass) && chown 5050:0 /tmp/pgpass && unset PG_PASSWORD && exec /entrypoint.sh'`
- **Healthcheck:** `/misc/ping`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/pgadmin`

**Category:** Analytics

[View on Railway →](https://railway.com/deploy/pgadmin-postgres)
