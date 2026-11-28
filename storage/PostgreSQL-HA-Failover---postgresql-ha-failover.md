# Deploy PostgreSQL HA Failover on Railway

PostgreSQL 18 HA: automated failover, read replica, zero configuration

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/postgresql-ha-failover)

## About

Deploying this template provisions a three-service PostgreSQL high-availability
formation in your Railway project:

| Component | Type | Source / Image | Persistent Volume | Public URL | Description |
| :--- | :--- | :--- | :---: | :---: | :--- |
| **`pgaf-monitor`** | Service | `wotonews/postgres-ha:v0.3.0` | Yes (`/data`) | No | pg_auto_failover monitor — the witness that arbitrates failover. |
| **`pgaf-primary`** | Service | `wotonews/postgres-ha:v0.3.0` | Yes (`/data`) | No | The primary Postgres node — accepts all writes and reads. |
| **`pgaf-replica`** | Service | `wotonews/postgres-ha:v0.3.0` | Yes (`/data`) | No | The standby node — hot streaming replica, promoted on failover. |

The three cluster services run the same image and self-organize: roles derive
from Railway-injected env (`RAILWAY_SERVICE_NAME` → monitor vs node,
`RAILWAY_PRIVATE_DOMAIN` → node identity). The first node to join becomes
primary; the second clones it via `pg_basebackup` and streams WAL.

- **Automated failover:** the monitor health-checks the primary every second;
  on failure it promotes the standby — no human intervention, no DNS tricks.
- **Automatic rejoin:** when the old primary returns (e.g. after a Railway
  redeploy), it is demoted and re-cloned as a standby. No split-brain, no
  manual `pg_rewind`.
- **Private networking:** nodes talk to each other over
  `.railway.internal` hostnames on Railway's private network. Nothing
  is exposed to the public internet by default.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgaf-monitor | `wotonews/postgres-ha:v0.3.0` | Database |
| pgaf-primary | `wotonews/postgres-ha:v0.3.0` | Database |
| pgaf-replica | `wotonews/postgres-ha:v0.3.0` | Database |

## Configuration

- **Volume:** `/data`

**Category:** Storage

[View on Railway →](https://railway.com/deploy/postgresql-ha-failover)
