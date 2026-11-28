# Deploy Paperclip on Railway

Self-host Paperclip: org charts, goals & budgets for your AI agent team.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-ai-agent)

## About

Paperclip is the open-source platform for running a company with AI agents. Not just another
agent tool — Paperclip gives your AI team an org chart, goals, budgets, heartbeats, ticketing,
and governance so agents like Claude, Codex, and OpenClaw operate as managed employees, not
one-off prompts. If OpenClaw is an employee, Paperclip is the company.

This template deploys a fully configured Paperclip instance with managed PostgreSQL and
persistent volume storage — browser-based setup at `/setup`, no SSH, no DevOps required.

---

Running Paperclip in production requires a persistent PostgreSQL database for auth and agent
state, a mounted volume for runtime data, a public HTTPS endpoint for the browser UI and agent
webhooks, and secure credential management for your LLM provider API keys. Without a managed
host, you're configuring Docker, networking, SSL, and volume mounts manually.

Railway handles all of it. This template provisions Paperclip alongside managed PostgreSQL,
mounts a persistent volume at `/paperclip`, and exposes your instance at a public HTTPS Railway
domain automatically. The browser-based `/setup` wizard generates your first admin invite and
authenticates your chosen LLM providers — no log scraping, no SSH access needed.

Typical cost: **~$5–10/month** on Railway's Hobby plan for the full stack. Paperclip itself
is free and open-source — you pay only for Railway compute and your LLM provider API usage.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| paperclip-ai | [sahilrupani/paperclip-ai](https://github.com/sahilrupani/paperclip-ai) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL to connect to Postgres database, used by the Data panel. |
| `HOST` | paperclip-ai | 0.0.0.0 | Network address the Paperclip server binds to inside the container. Keep 0.0.0.0 so Railway can reach it. |
| `PORT` | paperclip-ai | 3100 | Port the Paperclip server listens on; the public domain routes to 3100. Leave it as is. |
| `SERVE_UI` | paperclip-ai | true | Serves the Paperclip web dashboard from this same service. Keep true unless you host the UI elsewhere. |
| `DATABASE_URL` | paperclip-ai | - | Private connection string to the bundled Postgres service, referenced automatically, where companies, agents and tasks are stored. |
| `OPENAI_API_KEY` | paperclip-ai | (secret) | Optional. Your OpenAI key, for agents that run on OpenAI models such as Codex. |
| `PAPERCLIP_HOME` | paperclip-ai | /paperclip | Folder for Paperclip's config, instance files and agent workspaces. It sits on the attached volume so it survives redeploys. |
| `ANTHROPIC_API_KEY` | paperclip-ai | (secret) | Optional. Your Anthropic key, for agents that run on Claude models such as Claude Code. |
| `BETTER_AUTH_SECRET` | paperclip-ai | (secret) | Generated secret that signs login sessions. Keep it unchanged, or everyone is signed out. |
| `BETTER_AUTH_BASE_URL` | paperclip-ai | - | Public HTTPS address used for sign-in redirects. Update it if you add a custom domain. |
| `PAPERCLIP_PUBLIC_URL` | paperclip-ai | - | Public HTTPS address Paperclip uses in links and invites. Keep it the same as BETTER_AUTH_BASE_URL. |
| `PAPERCLIP_DEPLOYMENT_MODE` | paperclip-ai | authenticated | authenticated makes every visitor sign in before using Paperclip. Recommended on a public Railway domain. |
| `PAPERCLIP_DEPLOYMENT_EXPOSURE` | paperclip-ai | private | Controls how widely the instance is exposed; private is the recommended setting for a single team. |

## Configuration

- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`

**Category:** AI/ML · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/paperclip-ai-agent)
