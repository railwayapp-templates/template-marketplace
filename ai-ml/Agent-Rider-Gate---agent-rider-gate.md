# Deploy Agent Rider Gate on Railway

Spend caps, pre-action checks and signed receipts for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-rider-gate)

## About

Agent Rider Gate is a small service your AI agent calls before it acts. It checks the action against a signed spend cap (a Warrant), allows or refuses it, and files a signed, hash-chained receipt that names the rule it was checked against by that rule's source hash. Agents get a hard spending limit, and you get a tamper-evident record of every decision.

Hosting Agent Rider Gate means running one Node.js service next to a PostgreSQL database. The gate holds three generated secrets: one signs Warrants, one signs receipts, and one admin token mints Warrants. Postgres keeps the spend ledger and every receipt, so it needs a persistent volume. Each check runs in one database transaction with a per-workflow lock, so parallel calls can never spend past a cap. The gate reaches Postgres over Railway's private network, exposes a `/health` readiness endpoint that also checks the database, and needs no outside services, API keys or accounts to run.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Agent Rider Gate | [Slid-Phi-Labs/RiderVerse](https://github.com/Slid-Phi-Labs/RiderVerse) (root: /agent-rider-gate) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | Agent Rider Gate | 8080 | Port the gate listens on. Matches the HTTP proxy; leave as 8080. |
| `DATABASE_URL` | Agent Rider Gate | - | Private-network connection string for the bundled Postgres. Holds the spend ledger and receipts; set automatically. |
| `GATE_ADMIN_TOKEN` | Agent Rider Gate | (secret) | Admin bearer token for minting Warrants and reading receipt chains. Generated for you; keep it private. |
| `RECEIPT_SIGNING_SECRET` | Agent Rider Gate | (secret) | Secret that signs every receipt the gate files. Generated for you; changing it invalidates existing receipts. |
| `WARRANT_SIGNING_SECRET` | Agent Rider Gate | (secret) | Secret that signs Warrants (spend caps). Generated for you; changing it revokes every outstanding Warrant. |
| `WARRANT_MAX_TTL_SECONDS` | Agent Rider Gate | 86400 | Optional. Longest Warrant lifetime the gate will mint, in seconds (minimum 600). Default 86400 (24 hours). |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, Python, PLpgSQL, C, HTML, Shell, Dockerfile, CSS, Makefile

[View on Railway →](https://railway.com/deploy/agent-rider-gate)
