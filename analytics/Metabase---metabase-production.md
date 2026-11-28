# Deploy Metabase on Railway

BI dashboards and SQL for your team, admin ready on first boot

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-production)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/metabase-production?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=metabase-production)

[Metabase](https://www.metabase.com/) is an open-source business intelligence tool. You connect your databases (Postgres, MySQL, BigQuery, Snowflake, ClickHouse, MongoDB and about twenty more), then ask questions with a point-and-click query builder or SQL, turn the answers into charts and dashboards, and share them with your team, by email or Slack, or as embeds in your own app. This template runs Metabase v0.64.3.4 from the official image with its own Postgres as the application database. The admin account is created on first boot, so the setup wizard is never left open on a public URL.

The stack is two services: Metabase and Postgres.

- **Upstream's image, pinned.** Metabase runs `metabase/metabase` at a fixed release (v0.64.3.4), not `latest`. A thin wrapper ([source](https://github.com/two-workspaces/metabase)) adds two scripts and changes nothing else. Upgrading means bumping the tag.
- **Admin ready on first boot.** A fresh Metabase shows a setup wizard to whoever opens it first, and on a public Railway domain that could be anyone. Here a small script waits for Metabase to start, finishes the setup with `MB_ADMIN_EMAIL` and the generated `MB_ADMIN_PASSWORD`, and turns anonymous usage tracking back off. On later boots it does nothing.
- **Postgres as the application database.** Questions, dashboards, users and settings live in Postgres on a volume, not in the embedded H2 file Metabase uses by default (upstream warns against H2 for real use). Migrations run on every start.
- **Encrypted connection details.** `MB_ENCRYPTION_SECRET_KEY` is generated at deploy time and encrypts the passwords of the databases you connect.
- **Bounded memory.** The Java heap is capped at 1 GB (`JAVA_OPTS=-Xmx1g`), and every 5 minutes the wrapper drops the page cache of Metabase's 700 MB jar, which Railway would otherwise bill as RAM.
- **Sample data included.** Metabase's Sample Database (an e-commerce dataset) is there from the start, so you can try questions and dashboards before connecting your own data.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `postgres:17.11-alpine` | Database |
| Metabase | [two-workspaces/metabase](https://github.com/two-workspaces/metabase) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | metabase | Database name |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Auto-generated database password |
| `PORT` | Metabase | 3000 | Port Railway routes the public domain to - leave as is. |
| `JAVA_OPTS` | Metabase | -Xmx1g | JVM options. -Xmx caps the Java heap; raise it (e.g. -Xmx2g) for many users or big result sets. |
| `MB_DB_HOST` | Metabase | - | Postgres host (private network) |
| `MB_DB_PASS` | Metabase | - | Postgres password |
| `MB_DB_PORT` | Metabase | 5432 | Postgres port |
| `MB_DB_TYPE` | Metabase | postgres | Metabase's own application database type |
| `MB_DB_USER` | Metabase | (secret) | Postgres user |
| `MB_SITE_URL` | Metabase | - | Public URL Metabase uses in links, emails and embeds. Change it after adding a custom domain. |
| `MB_DB_DBNAME` | Metabase | - | Postgres database |
| `MB_JETTY_HOST` | Metabase | :: | Listen on IPv4 and IPv6 so Railway's private network can reach Metabase - leave as is. |
| `MB_JETTY_PORT` | Metabase | 3000 | HTTP port Metabase listens on - leave as is. |
| `MB_ADMIN_EMAIL` | Metabase | - | Email for the first admin account, created on first boot. You sign in with it. |
| `MB_ADMIN_PASSWORD` | Metabase | (secret) | Password for the first admin account, generated at deploy time. Used once on first boot; change it in Metabase afterwards (Account settings -> Password). |
| `MB_ENCRYPTION_SECRET_KEY` | Metabase | (secret) | Encrypts the connection details of the databases you add. Keep it: without it Metabase can't read them. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/metabase-production)
