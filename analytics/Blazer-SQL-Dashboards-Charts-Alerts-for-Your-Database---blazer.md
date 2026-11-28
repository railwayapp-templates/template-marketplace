# Deploy Blazer | SQL Dashboards, Charts & Alerts for Your Database on Railway

Blazer 3.5: SQL queries, charts, dashboards and alerts on your database

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/blazer)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/blazer?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=blazer)

[Blazer](https://github.com/ankane/blazer) is a business intelligence tool for people who know SQL: write a query, get a table, a line or bar chart, a map or a forecast, put queries on dashboards with a shared date-range picker, and turn any query into a check that emails or posts to Slack when it starts failing or spots an anomaly. It connects to Postgres, MySQL, ClickHouse, SQL Server, BigQuery, Snowflake and more. A lightweight Metabase or Redash alternative, and this template runs it on Railway behind a password.

Two services:

- **Blazer**: the official `ankane/blazer` image, pinned to a release, on your Railway domain.
- **Postgres**: Blazer's own database for queries, dashboards, checks and the audit log. Private, with a generated password and its own volume.

What the template adds:

- **Password from the first second.** Basic auth with a generated password; only `/health` is open.
- **Databases are variables.** `BLAZER_DATABASE_URL` is the data source called "main"; each `BLAZER_DATABASE_URL_‹NAME›` adds a data source called `‹name›`. `clickhouse://user:pass@host:8123/db` URLs use Blazer's ClickHouse adapter. No config file to edit, no rebuild.
- **Checks that actually run.** Blazer's checks need a scheduler; here it runs inside the web server ("5 minutes", "1 hour" and "1 day" schedules, plus the daily failing-checks email), so there is no second service to pay for.
- **Forecasts and anomaly detection in the box.** Prophet forecasting and anomaly checks run locally, no data goes to an outside API.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| Blazer | [two-workspaces/blazer](https://github.com/two-workspaces/blazer) (root: /) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | blazer | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Blazer | 8080 | Port Blazer listens on - leave as is |
| `SMTP_URL` | Blazer | - | For check emails: smtp://user:password@host:587 (outbound SMTP needs Railway Pro) |
| `DATABASE_URL` | Blazer | - | Blazer's own database (queries, dashboards, checks) - leave as is |
| `BLAZER_PASSWORD` | Blazer | (secret) | Sign-in password (HTTP basic auth) |
| `BLAZER_USERNAME` | Blazer | (secret) | Sign-in name (HTTP basic auth) |
| `SECRET_KEY_BASE` | Blazer | (secret) | Rails secret - leave as is |
| `BLAZER_TIME_ZONE` | Blazer | Etc/UTC | Time zone for dates in results, e.g. Europe/Berlin |
| `BLAZER_FROM_EMAIL` | Blazer | - | Sender address for check emails |
| `BLAZER_DATABASE_URL` | Blazer | - | The database to query, e.g. ${{Postgres.DATABASE_URL}} of your app. Empty = Blazer's own database. Add more as BLAZER_DATABASE_URL_<NAME> |
| `BLAZER_SLACK_WEBHOOK_URL` | Blazer | - | Slack incoming webhook for check alerts |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Ruby, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/blazer)
