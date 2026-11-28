# Deploy d8a | Warehouse-Native GA4 Analytics on ClickHouse on Railway

d8a: GA4-compatible analytics into ClickHouse, with Blazer dashboards

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/d8a)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/d8a?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=d8a)

[d8a](https://d8a.tech) is open-source, warehouse-native web analytics that speaks the Google Analytics 4 protocol: point your existing GA4 tag (gtag.js or Google Tag Manager) at it, and every event lands as a row in your own ClickHouse, already joined into sessions with source, medium, landing page, country, device and browser. No sampling, no data retention limits, no Google. This template pairs it with ClickHouse and with Blazer for dashboards, so you get reports on day one and plain SQL on your raw events.

Four services:

- **d8a**: the official image, pinned to a release, on your Railway domain. It receives GA4 hits, builds sessions and writes them to ClickHouse. Its volume keeps the in-flight sessions and the DB-IP geolocation database across restarts.
- **ClickHouse**: the events table. Private, with a generated password and its own volume, sized for a service rather than the 48 cores Railway's hosts report.
- **Blazer**: SQL dashboards on top, behind a password, with a ready-made "Website analytics" dashboard: visitors, sessions and pageviews by day, top pages, sources, landing pages, countries, devices and browsers, all with a date-range picker.
- **Postgres**: Blazer's own saved queries and dashboards.

What the template adds:

- **Real visitor locations.** d8a trusts Railway's edge for the visitor's address, so countries are the visitors', and the last octet is masked before storage.
- **Read-only dashboards.** Blazer connects to ClickHouse as its own read-only user, so a query typed in Blazer can't change or delete events.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| ClickHouse | [two-workspaces/d8a](https://github.com/two-workspaces/d8a) (root: /clickhouse) | Database |
| Blazer | [two-workspaces/blazer](https://github.com/two-workspaces/blazer) (root: /) | Web service |
| d8a | `ghcr.io/d8a-tech/d8a:1.5.1` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | blazer | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `CLICKHOUSE_DB` | ClickHouse | d8a | Database for the events |
| `CLICKHOUSE_USER` | ClickHouse | (secret) | ClickHouse admin user (d8a writes as it) |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Auto-generated admin password |
| `CLICKHOUSE_BLAZER_PASSWORD` | ClickHouse | (secret) | Auto-generated password of the read-only 'blazer' user |
| `CLICKHOUSE_DEFAULT_ACCESS_MANAGEMENT` | ClickHouse | 1 | Lets the admin user manage users and grants |
| `PORT` | Blazer | 8080 | Port Blazer listens on - leave as is |
| `SMTP_URL` | Blazer | - | For check emails: smtp://user:password@host:587 (outbound SMTP needs Railway Pro) |
| `BLAZER_SEED` | Blazer | d8a | Adds the Website analytics dashboard on first boot |
| `DATABASE_URL` | Blazer | - | Blazer's own database (queries, dashboards, checks) - leave as is |
| `BLAZER_TIMEOUT` | Blazer | 60 | Query time limit in seconds |
| `BLAZER_PASSWORD` | Blazer | (secret) | Sign-in password (HTTP basic auth) |
| `BLAZER_USERNAME` | Blazer | (secret) | Sign-in name (HTTP basic auth) |
| `SECRET_KEY_BASE` | Blazer | (secret) | Rails secret - leave as is |
| `BLAZER_TIME_ZONE` | Blazer | Etc/UTC | Time zone for dates in results, e.g. Europe/Berlin |
| `BLAZER_FROM_EMAIL` | Blazer | - | Sender address for check emails |
| `BLAZER_DATABASE_URL_D8A` | Blazer | - | d8a's events in ClickHouse, read-only - leave as is |
| `BLAZER_SLACK_WEBHOOK_URL` | Blazer | - | Slack incoming webhook for check alerts |
| `PORT` | d8a | 8080 | Port Railway routes to - leave as is |
| `PROTOCOL` | d8a | ga4 | Tracking protocol: ga4 (gtag.js / GTM hits to /g/collect), d8a (d8a web tracker) or matomo |
| `SERVER_PORT` | d8a | 8080 | Port d8a listens on - leave as is |
| `DBIP_ENABLED` | d8a | true | Visitor country/city from the DB-IP Lite dataset (downloaded by d8a) |
| `SESSIONS_TIMEOUT` | d8a | 30m | Inactivity after which a session closes and is written |
| `WAREHOUSE_DRIVER` | d8a | clickhouse | Where sessions are written - leave as is |
| `STORAGE_SPOOL_ENABLED` | d8a | true | Buffer closed sessions on the volume before writing them |
| `SERVER_TRUSTED_PROXIES` | d8a | 100.64.0.0/10 | Railway's proxy network: visitor IPs come from its X-Real-IP header |
| `WAREHOUSE_CLICKHOUSE_DB` | d8a | - | ClickHouse database |
| `WAREHOUSE_CLICKHOUSE_HOST` | d8a | - | ClickHouse host - private network only |
| `WAREHOUSE_CLICKHOUSE_PORT` | d8a | 9000 | ClickHouse native port |
| `WAREHOUSE_CLICKHOUSE_USER` | d8a | (secret) | ClickHouse user |
| `WAREHOUSE_CLICKHOUSE_PASSWORD` | d8a | (secret) | ClickHouse password |
| `PROPERTY_SETTINGS_IP_MASKING_LEVEL` | d8a | 1 | Stored IP addresses: 0 full, 1 IPv4 /24 IPv6 /48, 2 /16 /32, 3 drop |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/var/lib/clickhouse`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/healthz`
- **Volume:** `/storage`

**Category:** Analytics · **Languages:** Dockerfile, Ruby, Shell

[View on Railway →](https://railway.com/deploy/d8a)
