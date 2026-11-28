# Deploy Postgres Observer on Railway

Monitor Railway and an existing PostgreSQL database in one dashboard.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgres-observer)

## About

A deployable Railway dashboard for infrastructure and PostgreSQL telemetry.

Railway data includes services, environments, deployment IDs, deployment status, rollback availability, CPU use and limits, memory use and limits, network transfer, persistent disk, ephemeral disk, backup storage, regions, and deployment grouping.

PostgreSQL data includes database size, connection use, cache hit ratio, commits, rollbacks, deadlocks, temporary data, row activity, locks, table sizes, indexes, scans, dead rows, vacuum history, analyze history, and statement performance when `pg_stat_statements` is available.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres Observer | [pagetree/railway-postgresql-dashboard-template](https://github.com/pagetree/railway-postgresql-dashboard-template) | Worker |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `DASHBOARD_PASSWORD` | (secret) |

**Category:** Observability · **Languages:** TypeScript, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/postgres-observer)
