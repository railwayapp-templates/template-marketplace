# Deploy Paperclip on Railway

Run teams of AI agents with goals, budgets, approvals and an org chart.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-ai-agents)

## About

![Paperclip logo](https://raw.githubusercontent.com/paperclipai/paperclip/master/ui/public/android-chrome-512x512.png)

Paperclip is an open source **control plane for teams of AI agents**. It looks like a task manager, but underneath it gives agents what an organisation gives people: an org chart with roles and reporting lines, goals and tickets with context, scheduled heartbeats that wake agents up, per-agent budgets that stop runaway spending, and approval gates before work ships. You bring the agents: Claude Code, Codex, Cursor, Gemini CLI, OpenCode, OpenClaw, shell scripts or any HTTP webhook. Paperclip is a Node.js server with a React UI, MIT-licensed, with about 113,000 GitHub stars. This template runs the full server on Railway with managed PostgreSQL, a Railway object storage bucket for attachments and agent artifacts, and a volume for instance data. It starts in authenticated, internet-facing mode, and the first admin is claimed through a private invite link printed in the deploy log. Hosting costs about $10–25/month on Railway, plus whatever your agents spend on model APIs.

---

A single coding agent in a terminal is easy to run. A dozen agents working toward a business goal is not: who assigns work, who checks it, how much may each one spend, and what happens at 3 a.m. when one loops? Paperclip answers those questions with familiar company structure.

**Goals, not prompts.** You set a company goal, hire agents into roles such as CEO, engineer, designer or marketer, and break the goal into projects and tickets. Each ticket carries the context an agent needs, so work stays tied to the outcome you care about.

**Heartbeats and budgets.** Agents wake on a schedule or when work arrives, check their queue and act. Each agent has a spending budget, and Paperclip stops work when it's reached, so a runaway loop can't drain your API credits.

**Approvals and governance.** Strategy, merges, releases or any step you choose can require a human approval. Every run, decision and cost is logged so you can see what happened and why.

**Bring your own agents.** Adapters cover popular coding and agent CLIs, custom processes and HTTP endpoints. Agents that run inside this container need their own model credentials, such as `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`, added as variables.

**Claiming the instance.** In public mode Paperclip turns off the open "claim this instance" screen so a stranger can't take it over. Instead, the wrapper prints a one-time `/invite/pcp_bootstrap_...` link in the deploy logs, which only members of your Railway project can read.

Typical cost: **~$10–25/month** on Railway for the server, database and bucket at small scale. Agent model usage is billed by your providers, under the budgets you set.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| paperclip | [gridalpha/paperclip-railway](https://github.com/gridalpha/paperclip-railway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | paperclip | 3100 | Port the Paperclip server and UI listen on; matches the public domain. |
| `DATABASE_URL` | paperclip | - | Private Postgres connection string, referenced from the Postgres service. |
| `AWS_ACCESS_KEY_ID` | paperclip | - | Bucket access key, read by the AWS SDK. |
| `BETTER_AUTH_SECRET` | paperclip | (secret) | Signs login sessions; generated per deploy, keep it stable. |
| `AWS_SECRET_ACCESS_KEY` | paperclip | (secret) | Bucket secret key, read by the AWS SDK. |
| `PAPERCLIP_DEPLOYMENT_MODE` | paperclip | authenticated | Requires sign-in for every user. |
| `PAPERCLIP_STORAGE_PROVIDER` | paperclip | s3 | Store attachments and agent artifacts in the Railway bucket. |
| `PAPERCLIP_STORAGE_S3_BUCKET` | paperclip | - | Bucket name, referenced from the paperclip-storage bucket. |
| `PAPERCLIP_STORAGE_S3_REGION` | paperclip | - | Bucket region, referenced from the paperclip-storage bucket. |
| `PAPERCLIP_DEPLOYMENT_EXPOSURE` | paperclip | public | Internet-facing mode; the instance is claimed via the bootstrap invite in the deploy log. |
| `PAPERCLIP_STORAGE_S3_ENDPOINT` | paperclip | - | S3 endpoint URL, referenced from the paperclip-storage bucket. |
| `PAPERCLIP_TOOL_ACTION_SIGNING_SECRET` | paperclip | (secret) | Signs tool-action approvals; generated per deploy. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot |
| `DATABASE_URL` | Postgres | - | Private connection string |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`
- **Volume:** `/var/lib/postgresql/data`

**Category:** Automation · **Languages:** JavaScript, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/paperclip-ai-agents)
