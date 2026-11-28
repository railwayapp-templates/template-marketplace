# Deploy Paperclip on Railway

Paperclip [Nov'26] — run Claude Code and Codex agent teams on Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/paperclip-agent-orchestration)

## About

Paperclip is an open-source Node.js and React app for running a team of AI agents as an organisation. Hire Claude Code, Codex, OpenCode or Gemini agents into an org chart, give them roles, managers, budgets and long-lived goals, then approve and audit their work from one board. This template deploys it with Postgres and a volume holding the thing the quickstart glosses over: agent credentials.

Paperclip self-hosts cleanly. Getting agents to actually authenticate is where every deployment stalls, and the obvious route is the one that does not work.

**The in-UI login buttons do not work on a self-hosted instance.** Paperclip's in-browser sign-in flows for Claude and Codex each acquire a sandbox lease, and sandbox providers are not bundled in the self-hosted image. Clicking them is the first thing anyone tries, and it fails. Authenticate out of band: `CLAUDE_CODE_OAUTH_TOKEN` or `ANTHROPIC_API_KEY` for Claude, and for Codex, `railway ssh` into the service and run `codex login` there.

**Codex credentials land in a specific place, and ownership matters.** The image sets `HOME=/paperclip`, so a login inside the container writes to `/paperclip/.codex` — on the volume, surviving restarts. Follow it with `chown -R node:node /paperclip/.codex` or the agent fails with `configuration_incomplete` and a message about no Codex credentials for the managed home, which reads like a missing login rather than a permissions fault.

**Agents run inside your container, not in a sandbox.** Budgets and approvals are real and useful, but they cap spend, not reach. An agent working a task has the container's filesystem and whatever credentials you put there. Give scoped repository access rather than broad tokens, and decide what you are comfortable with before assigning a long-lived goal.

**Subscription auth is cheaper and raises a question worth answering.** `CLAUDE_CODE_OAUTH_TOKEN` bills agent work against your Claude Pro or Max plan rather than metered API, which changes the economics substantially. Those are individual subscriptions, and driving a standing team of agents from one on a server is worth checking against your provider's terms first.

**One gigabyte is not enough.** Railway's trial caps each service at 1 GB, and because agents run inside the Paperclip container rather than beside it, memory scales with how many work at once. Budget for concurrency, not the idle server.

**Autonomy is the feature and the risk.** Long-lived goals mean agents act while nobody watches. Set per-agent budgets and approval gates before the first goal, not after the first surprise — overspend pausing an agent is a backstop, not a plan.

Typical cost: **~$25–45/month** for Paperclip and Postgres at $10/GB/month RAM, $20/vCPU/month CPU and $0.15/GB/month volumes, driven almost entirely by concurrent agent memory. Model usage bills separately to your provider or your subscription.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| paperclip | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `PORT` | paperclip | 3100 | Port Paperclip listens on inside the container; the Railway domain points here. Leave it at 3100. |
| `DATABASE_URL` | paperclip | - | Postgres connection string from the Postgres service, filled in automatically over the private network. |
| `PAPERCLIP_URL` | paperclip | - | Address Paperclip uses for links and sign-in callbacks: the Railway domain. |
| `BETTER_AUTH_SECRET` | paperclip | (secret) | Generated key that signs login sessions. Keep it unchanged. |
| `PAPERCLIP_PUBLIC_URL` | paperclip | - | Public address shown to people and agents. Update it with PAPERCLIP_URL for a custom domain. |
| `PAPERCLIP_DEPLOYMENT_MODE` | paperclip | authenticated | authenticated means everyone must sign in, the right mode for a public server. |
| `HEARTBEAT_SCHEDULER_ENABLED` | paperclip | true | Wakes agents up on their schedules. |
| `PAPERCLIP_SECRETS_MASTER_KEY` | paperclip | (secret) | Generated master key that encrypts stored agent secrets. Never change it once in use. |
| `PAPERCLIP_DEPLOYMENT_EXPOSURE` | paperclip | public | public applies the stricter checks for a server reachable from the internet. |
| `PAPERCLIP_MIGRATION_AUTO_APPLY` | paperclip | true | Updates the database on start, so a redeploy brings you to the latest version. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/paperclip`

**Category:** AI/ML · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/paperclip-agent-orchestration)
