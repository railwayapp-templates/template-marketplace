# Deploy Paperclip | Run Teams of AI Agents (Claude Code, Codex) on Railway

Run an AI agent company: org chart, goals, budgets. Claude Code and Codex

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-or-run-teams-of-ai-agents-clau)

## About

Paperclip is an open-source app to run a team of AI agents like a company. Give it a goal, hire agents such as Claude Code, Codex, Gemini CLI or OpenCode into an org chart, set budgets, and approve their work from one dashboard. It is a self-hosted alternative to CrewAI-style agent orchestration.

![Paperclip: a team of agents for every person](https://raw.githubusercontent.com/paperclipai/paperclip/debfa75a7a851efa92a3757572c1669008e73776/doc/assets/banner.jpg)

This template runs the official Paperclip image with Postgres on Railway's private network, each with its own volume.

Out of the box, the first person to sign up on a new Paperclip install can claim it as admin. This template creates your admin from `ADMIN_EMAIL` and a generated password before the server starts, so a stranger can't take over your instance.

After deploying:

1. Open the Paperclip service's public URL.
2. Sign in with `ADMIN_EMAIL` and `ADMIN_PASSWORD` from the service's Variables tab.
3. Create a company and set its goal.
4. Under Apps → Connections, connect a Claude or Codex subscription or paste an API key.
5. Hire your first agent.

A GitHub Action checks for new stable Paperclip releases every day and smoke-tests each one before it reaches you. Railway then shows an update notice, and you apply it when it suits you.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Paperclip | [railhost/paperclip-railway](https://github.com/railhost/paperclip-railway) (branch: main) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `ADMIN_EMAIL` | Paperclip | - | Email for the first admin. Paperclip creates this user on the first boot, so nobody else can claim the instance. |
| `DATABASE_URL` | Paperclip | - | Postgres on the private network. |
| `ADMIN_PASSWORD` | Paperclip | (secret) | Password for the first admin. Keep it: changing this variable later does not change the login. |
| `BETTER_AUTH_SECRET` | Paperclip | (secret) | Signs login sessions. Changing it signs everyone out. |
| `PAPERCLIP_PUBLIC_URL` | Paperclip | - | The URL you open Paperclip at. Paperclip refuses other hostnames, so change it if you add your own domain. |
| `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` | Paperclip | (secret) | Signs tool actions that wait for approval. Change it only when no approvals are pending. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** Shell, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/paperclip-or-run-teams-of-ai-agents-clau)
