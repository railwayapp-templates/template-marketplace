# Deploy Metabase on Railway

Metabase BI dashboards on a private Postgres, admin set at deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/metabase-4)

## About

[Metabase](https://github.com/metabase/metabase) (AGPL-3.0) is an open-source business intelligence tool: connect your databases, ask questions with a query builder or SQL, and share dashboards with your team.

This template runs the official Metabase image (v0.65.6) with its own Postgres on Railway's private network, and the admin account set at deploy.

A new Metabase shows a setup wizard to whoever opens it first, and that person becomes the admin. On a public URL that could be anyone. Here the deploy form asks for your email, a password is generated into `MB_ADMIN_PASSWORD`, and a start step completes the setup from inside the container as soon as Metabase answers. Metabase then stops offering the setup token, so nobody can claim the instance after you. Open `METABASE_URL` and sign in.

Metabase keeps its own data (users, questions, dashboards) in Postgres instead of its built-in H2 file, which Metabase's docs say not to use in production. The credentials of the databases you connect are encrypted with `MB_ENCRYPTION_SECRET_KEY`, generated per deploy; keep it, because Metabase can't read those credentials without it.

Before publishing I tested it on Railway. By the time the public URL answered, Metabase reported the setup as done and exposed no setup token, and the API returned 401 without a session. The admin signed in, I connected the template's Postgres as a data source, ran `SELECT 6 * 7` through Metabase (it returned 42) and saved it as a question. After restarting Metabase and Postgres, the admin signed in again and the saved question still ran.

Metabase is a Java app and needs memory: with the template's heap limit (`JAVA_OPTS=-Xmx1536m`) it used about 2.1 GB of RAM and Postgres 0.3 GB, roughly $24 a month on Railway's usage pricing. A trial account's 1 GB limit is too small (I watched it get killed on startup), so this needs a Hobby plan or higher. Two things need setup after the deploy: email subscriptions and alerts, because Railway blocks outbound SMTP below the Pro plan (Slack delivery works), and Metabase's AI features, which need an LLM provider set up under Admin settings. Until then Metabase logs an error about a missing "anthropic" connection, which is harmless.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Metabase | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /metabase) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Metabase | 3000 | Port Railway routes to |
| `JAVA_OPTS` | Metabase | -Xmx1536m | Java heap limit (Metabase uses about 2 GB in all with it); raise it for many users or big queries |
| `MB_DB_HOST` | Metabase | - | Postgres over the private network |
| `MB_DB_PASS` | Metabase | - | Database password |
| `MB_DB_PORT` | Metabase | 5432 | Postgres port |
| `MB_DB_TYPE` | Metabase | postgres | Store Metabase's data in Postgres |
| `MB_DB_USER` | Metabase | (secret) | Database user |
| `MB_SITE_URL` | Metabase | - | Public URL, used in links and emails |
| `MB_DB_DBNAME` | Metabase | - | Database name |
| `MB_SITE_NAME` | Metabase | Metabase | Site name set at first start |
| `METABASE_URL` | Metabase | - | Open this and sign in with MB_ADMIN_EMAIL and MB_ADMIN_PASSWORD |
| `MB_JETTY_PORT` | Metabase | 3000 | Metabase port |
| `MB_ADMIN_EMAIL` | Metabase | - | Email of the admin account, created on first start. Sign in with it and MB_ADMIN_PASSWORD |
| `MB_ADMIN_PASSWORD` | Metabase | (secret) | Password of the admin account (generated) |
| `MB_ENCRYPTION_SECRET_KEY` | Metabase | (secret) | Encrypts the credentials of databases you connect (generated). Keep it |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | Metabase | true | Lets the Alpine-based image resolve Railway private domains |
| `POSTGRES_DB` | Postgres | metabase | Metabase's own application database |
| `POSTGRES_USER` | Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password (generated) |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** Analytics · **Tags:** metabase, bi, dashboards, analytics, postgres, sql · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/metabase-4)
