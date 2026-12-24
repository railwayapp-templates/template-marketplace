# Deploy SigNoz on Railway

Open source APM with OpenTelemetry traces, logs and metrics on ClickHouse

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/signoz-4)

## About

SigNoz is an open-source observability platform: traces, logs, metrics, dashboards and alerts in one app, built on OpenTelemetry and ClickHouse. This template runs the current SigNoz release on Railway with four services, a key-protected ingest endpoint and an admin account created for you at deploy time.

SigNoz has three moving parts: the SigNoz app (web UI, query API and alert manager), an OpenTelemetry Collector that receives telemetry and writes it to ClickHouse, and ClickHouse itself. SigNoz keeps users, dashboards and alert rules in a relational database, which here is Railway Postgres.

On Railway this becomes:

- **SigNoz**: the official `signoz/signoz` image, on a public domain. Open it and sign in with the admin email you chose and the generated `SIGNOZ_USER_ROOT_PASSWORD`.
- **Ingester**: SigNoz's OpenTelemetry Collector. It runs the ClickHouse schema migrations on boot, then accepts OTLP. Its public domain takes OTLP over HTTP and requires `Authorization: Bearer `. Services in the same Railway project can skip the key and send over the private network (gRPC on 4317, HTTP on 4319).
- **ClickHouse**: ClickHouse 25.12 with an embedded ClickHouse Keeper, so no separate ZooKeeper service is needed. It is private, password-protected and stores data on a volume.
- **Postgres**: Railway's Postgres for SigNoz's own metadata.

The ClickHouse and Ingester build files are public at [github.com/ThallesP/signoz-on-railway](https://github.com/ThallesP/signoz-on-railway). They follow SigNoz's official Foundry single-node layout.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Ingester | [ThallesP/signoz-on-railway](https://github.com/ThallesP/signoz-on-railway) (root: /ingester) | Web service |
| SigNoz | `signoz/signoz:v0.157.2` | Web service |
| ClickHouse | [ThallesP/signoz-on-railway](https://github.com/ThallesP/signoz-on-railway) (root: /clickhouse) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `PORT` | Ingester | 4318 | Port of the public OTLP/HTTP endpoint that this service's Railway domain points to. |
| `INGESTION_KEY` | Ingester | - | Key your apps send as "Authorization: Bearer <key>" to this service's public OTLP endpoint. Services inside this project can use the private endpoints without it. |
| `CLICKHOUSE_DSN` | Ingester | - | Where the Ingester writes traces, logs and metrics, and runs the SigNoz schema migrations on boot. |
| `SIGNOZ_OPAMP_ENDPOINT` | Ingester | - | SigNoz's OpAMP endpoint, used to push pipeline settings from the SigNoz UI to the Ingester. |
| `PORT` | SigNoz | 8080 | Port the SigNoz dashboard and API listen on. |
| `SIGNOZ_USER_ROOT_EMAIL` | SigNoz | - | Email of the admin account created on first boot. You sign in to SigNoz with it. |
| `SIGNOZ_SQLSTORE_PROVIDER` | SigNoz | postgres | Store users, dashboards and alerts in Postgres instead of a local SQLite file. |
| `SIGNOZ_USER_ROOT_ENABLED` | SigNoz | true | Creates the admin account from the two variables above on first boot, so the dashboard isn't open for anyone to claim. |
| `SIGNOZ_USER_ROOT_PASSWORD` | SigNoz | (secret) | Password of the admin account. Generated for you; find it here after deploying. SigNoz requires an uppercase letter, a lowercase letter, a number and a symbol. |
| `SIGNOZ_GLOBAL_EXTERNAL__URL` | SigNoz | - | Public address of the dashboard, used in links SigNoz generates. |
| `SIGNOZ_TOKENIZER_JWT_SECRET` | SigNoz | (secret) | Secret that signs sign-in sessions. Changing it signs everyone out. |
| `SIGNOZ_GLOBAL_INGESTION__URL` | SigNoz | - | Address SigNoz shows in its onboarding screens for sending telemetry (the Ingester's public domain). |
| `SIGNOZ_SQLSTORE_POSTGRES_DSN` | SigNoz | - | Connection to the Postgres service. |
| `SIGNOZ_TELEMETRYSTORE_PROVIDER` | SigNoz | clickhouse | Telemetry store SigNoz reads traces, logs and metrics from. |
| `SIGNOZ_TELEMETRYSTORE_CLICKHOUSE_DSN` | SigNoz | - | Connection to the ClickHouse service over the private network. |
| `SIGNOZ_ALERTMANAGER_SIGNOZ_EXTERNAL__URL` | SigNoz | - | Public address used in links inside alert notifications. |
| `CLICKHOUSE_PASSWORD` | ClickHouse | (secret) | Password of ClickHouse's default user. SigNoz and the Ingester connect with it over the private network. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/clickhouse`

**Category:** Observability · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/signoz-4)
