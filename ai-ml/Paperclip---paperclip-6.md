# Deploy Paperclip on Railway

AI agent orchestration: teams, budgets, governance + Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-6)

## About

Paperclip is the app people use to manage AI agents for work: open-source orchestration for teams of AI agents, with org charts, budgets, governance, and a task manager UI. If your coding agent is an employee, Paperclip is the company.

This template deploys Paperclip in `authenticated` mode for internet-facing use, backed by a bundled PostgreSQL 18 database with persistent storage. The image (official upstream build, pinned, plus a thin Railway start wrapper) already ships the agent CLIs (Claude Code, Codex, OpenCode, Gemini) plus git, Python, and a Rust runner, so agents can execute inside the container. A volume at `/paperclip` keeps workspaces, secrets, and configuration across redeploys; the database lives on its own volume.

&gt; 🔄 **Actively maintained** — latest update **2026-10-28**: bundled PostgreSQL upgraded to 18.6 (from 17.11). The dated change history lives in this repository's `CHANGELOG.md`.

`DATABASE_URL` is composed from the database service over Railway's private network. The manifest requests generated secrets; if the current marketplace card prompts for blank secrets, generate strong unique values before deploying. Publication of these defaults is being verified separately. The start wrapper derives `PAPERCLIP_PUBLIC_URL` from the public domain on each boot. Public deployments intentionally disable browser board-claim; generate an operator-only first-admin invite as described below.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| postgres | `wotonews/postgres:v18.6-1` | Database |
| paperclip | `wotonews/paperclip:v2026.1005.0-4` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_PASSWORD` | postgres | (secret) | Password for the PostgreSQL superuser. Auto-generated; wire-up to Paperclip happens automatically via reference variables. |
| `DATABASE_URL` | paperclip | - | PostgreSQL connection string auto-composed from the bundled postgres service. Edit only to bring your own database. |
| `BETTER_AUTH_SECRET` | paperclip | (secret) | Secret used to sign auth sessions. Auto-generated via template secret function; rotate any time. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Volume:** `/paperclip`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/paperclip-6)
