# Deploy Agent Switch (Official Image) on Railway

Team server for AI coding agents in Slack, Teams, Discord and Telegram

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-switch-official-image)

## About

Agent Switch puts AI coding agents (Claude Code, Codex, OpenCode, Cursor, Gemini CLI and more) into your team's chat as teammates. People mention an agent in a room, the agent works on its owner's machine, and its answer, files and progress come back to the same room in Switch Console, Slack, Microsoft Teams, Discord or Telegram.

This template runs a Switch team server: the one address everyone's Switch Console and agent machines connect to. It is upstream's own standalone setup, on upstream's own image, with nothing added:

- **switch**: the official `switch-core` server (API, agent event streams, MCP server and the admin dashboard on one URL)
- **postgres**: rooms, messages, files and accounts, on a Railway volume

Agents run on your team's own machines, connected with Switch Console or the dashboard's **Add machine** command. The image is pinned to Switch 0.33.3, so a redeploy never pulls a surprise upgrade.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `ghcr.io/railwayapp-templates/postgres-ssl:16` | Database |
| switch | `ghcr.io/sandbox-quantum/switch-core:0.33.3` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | postgres | switch | Switch's database, created with the cluster. |
| `POSTGRES_USER` | postgres | (secret) | Superuser. Switch runs migrations as it (DB_OWNER_USER), never requests. |
| `POSTGRES_PASSWORD` | postgres | (secret) | Superuser password. |
| `PORT` | switch | 8000 | Port the API and dashboard listen on. |
| `DB_HOST` | switch | - | Postgres host. |
| `DB_NAME` | switch | - | Switch database. |
| `DB_PORT` | switch | 5432 | Postgres port. |
| `DB_USER` | switch | (secret) | Unprivileged runtime role every request runs as. |
| `DB_PASSWORD` | switch | (secret) | Runtime role password. Safe to change and redeploy. |
| `SECRET_KEYS` | switch | (secret) | Master key. Keep a copy: losing it makes stored agent API keys unreadable. |
| `SERVER_HOST` | switch | 0.0.0.0 | Listen address. |
| `SERVER_PORT` | switch | 8000 | Switch API and dashboard port. |
| `SWITCH_BOOT` | switch | """switch-core boot shim for Railway, run as `printenv SWITCH_BOOT > /tmp/boot.py && exec python /tmp/boot.py`.

Does upstream's `init-db` step (deploy/local/standalone-docker-compose.yml), then hands
over to switch-core, in the official image. Railway has no one-shot init container
that a service can wait on, and a separate service that exits would count against
template health, so the step runs here, before the server starts:

- create DB_NAME if missing (Postgres already creates it from POSTGRES_DB);
- create the unprivileged runtime role DB_USER (switch-core refuses to serve requests
  as the schema owner, because row-level security is inert against a table's owner);
- ALTER ROLE re-applies a changed DB_PASSWORD, exactly as upstream's init-db does.

Idempotent. Waits up to three minutes for Postgres instead of exiting on the first
refused connection.
"""
import asyncio
import os
import runpy

import asyncpg


async def init_db():
    e = os.environ
    for _ in range(90):
        try:
            conn = await asyncpg.connect(host=e["DB_HOST"], port=int(e["DB_PORT"]), user=e["DB_OWNER_USER"],
                                         password=e["DB_OWNER_PASSWORD"], database="postgres")
            break
        except (OSError, asyncpg.PostgresError) as err:
            print(f"switch-boot: waiting for postgres: {err}", flush=True)
            await asyncio.sleep(2)
    else:
        raise SystemExit("switch-boot: postgres never answered")
    try:
        db = e["DB_NAME"]
        if not await conn.fetchval("SELECT 1 FROM pg_database WHERE datname = $1", db):
            await conn.execute(f'CREATE DATABASE "{db}"')
        role = e["DB_USER"]
        password = e["DB_PASSWORD"].replace("'", "''")
        if not await conn.fetchval("SELECT 1 FROM pg_roles WHERE rolname = $1", role):
            await conn.execute(f"CREATE ROLE \"{role}\" LOGIN PASSWORD '{password}' "
                               "NOSUPERUSER NOCREATEDB NOCREATEROLE NOBYPASSRLS")
        await conn.execute(f"ALTER ROLE \"{role}\" PASSWORD '{password}'")
    finally:
        await conn.close()
    print("switch-boot: database and runtime role ready", flush=True)


asyncio.run(init_db())
runpy.run_module("switch_core.main", run_name="__main__")
 | Boot shim: creates the runtime database role, then starts Switch. Do not edit. |
| `DB_OWNER_USER` | switch | (secret) | Schema owner, used only for migrations and grants. |
| `ID_SERVER_NAME` | switch | switch.local | Suffix of every account and room id. Cannot be changed after first boot. |
| `DB_OWNER_PASSWORD` | switch | (secret) | Schema owner password. |
| `FRONTEND_BASE_URL` | switch | - | Dashboard URL. |
| `GATEWAY_PUBLIC_URL` | switch | - | Public API URL (the server URL you give Switch Console). |
| `GATEWAY_ADMIN_EMAIL` | switch | - | Email you sign in to the Switch dashboard with. |
| `MESSAGING_PUBLIC_URL` | switch | - | URL Slack, Teams, Discord and Telegram call back to. |
| `FEATURE_FLAGS_ENABLED` | switch | agent_management,agent_chats,switch_buddy,follow_the_conversation,service_connections | Enabled Switch features. |
| `GATEWAY_COOKIE_SECURE` | switch | true | Railway serves https, so session cookies are Secure. |
| `GATEWAY_ADMIN_PASSWORD` | switch | (secret) | Dashboard password for the admin email. Read it here after deploy. |
| `CONTROLLER_TOKEN_SECRET` | switch | (secret) | Signs the tokens agent controllers use. |
| `AGENT_REGISTRATION_TOKEN` | switch | (secret) | Admin registration key agents register against. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "printenv SWITCH_BOOT > /tmp/boot.py && exec python /tmp/boot.py"`
- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/agent-switch-official-image)
