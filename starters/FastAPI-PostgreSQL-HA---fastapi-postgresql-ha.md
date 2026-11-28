# Deploy FastAPI PostgreSQL HA on Railway

FastAPI + self-healing PostgreSQL: auto-failover, read replica, migrations

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/fastapi-postgresql-ha)

## About

Deploy FastAPI HA on Railway and get a production-ready Python 3.15 API backed by self-healing PostgreSQL: automated failover, a streaming read replica, Alembic migrations, health probes, and OpenTelemetry telemetry in one click.

Hosting FastAPI HA on Railway pairs the lean FastAPI starter stack (uv-locked Python 3.15, hardened multi-stage image, JSON logging, native OTel) with our own pg_auto_failover cluster: a monitor, a primary, and a hot standby that clones via WAL streaming. The app connects through a multi-host URL pinned to read-write sessions, so when the monitor promotes the standby your API keeps writing — seconds of blip instead of an outage. Nodes talk over Railway's private network only; nothing database-facing is exposed to the internet.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgaf-primary | `wotonews/postgres-ha:v0.3.0` | Database |
| fastapi | `wotonews/fastapi-ha:v1.1.1` | Worker |
| pgaf-monitor | `wotonews/postgres-ha:v0.3.0` | Database |
| pgaf-replica | `wotonews/postgres-ha:v0.3.0` | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Internal HTTP port; Railway injects it and the entrypoint binds it automatically. |
| `LOG_LEVEL` | info | Log verbosity: debug, info, warning, error. Logs ship as structured JSON. |
| `ENVIRONMENT` | production | Deployment environment label (production, staging, …). |
| `DATABASE_URL` | - | Multi-host failover URL over the private network: writes follow the primary across failover. Set explicitly to use an external database. |
| `RUN_MIGRATIONS` | true | Run Alembic migrations (alembic upgrade head) before serving; they target the read-write primary automatically. |
| `WEB_CONCURRENCY` | 2 | Number of Uvicorn workers (read natively by the FastAPI CLI). Start at 2; scale with CPU. |

## Configuration

- **Volume:** `/data`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/fastapi-postgresql-ha)
