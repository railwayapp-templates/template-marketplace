# Deploy Agent Blueprint on Railway

Eve coding agent that works on your repo and opens draft pull requests.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agent-blueprint-railway)

## About

Agent Blueprint is 53 skills that take a coding agent from an idea to a reviewed pull request. This template runs them as a hosted agent built on Eve. You send it a request, it
 works on your GitHub repository in a Daytona sandbox, and it opens a draft pull request.

 ## About Hosting Agent Blueprint

 The template deploys two services: the agent, built from `eve/Dockerfile`, and Postgres, which keeps the agent's runs so a run survives a redeploy. Before you deploy, create a
 GitHub App for the one repository the agent works on, a Daytona API key and a Vercel AI Gateway API key. The build needs the Daytona key because it prepares the sandbox
 snapshot. After the deploy, generate a domain for the agent service and connect a channel: Slack, Linear, Telegram or an MCP client.

 ## Common Use Cases

 - Delegate a Linear issue and get a draft pull request back
 - Start a run from Claude Code or Claude.ai over MCP and let it work on the server
 - Send a feature request from Slack or Telegram

 ## Dependencies for Agent Blueprint Hosting

 - A GitHub App with read and write access to Contents and Pull requests
 - A Daytona account and API key
 - A Vercel AI Gateway API key on a team with credits

 ### Deployment Dependencies

 - [Setup guide](https://github.com/Ninety2UA/agent-blueprint/blob/main/eve/README.md)
 - [Eve docs](https://eve.dev/docs)
 - [AI Gateway authentication](https://vercel.com/docs/ai-gateway/authentication)

 ## Why Deploy Agent Blueprint on Railway?

 The agent and its Postgres run in one project. The template sets the health check, the database bootstrap before each deploy and a 60-second draining time, so a step that is
 running during a redeploy is released and retried.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| agent | [Ninety2UA/agent-blueprint](https://github.com/Ninety2UA/agent-blueprint) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | The database Postgres creates on first start. Leave it as is.   |
| `DATABASE_URL` | Postgres | - | The database's connection string. The agent reads it. Leave it as is.  |
| `POSTGRES_USER` | Postgres | (secret) | The user Postgres creates on first start. Leave it as is. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | That user's password, generated for you. Leave it as is. |
| `AB_MCP_TOKEN` | agent | (secret) | - |
| `AB_TRUST_PROXY` | agent | 1 | Trusts the headers from Railway's edge. Without it MCP answers every request 403. Leave it at 1.  |
| `DAYTONA_API_KEY` | agent | (secret) | Your Daytona API key, from the dashboard under API Keys. The build needs it too. |
| `SLACK_BOT_TOKEN` | agent | (secret) | - |
| `AB_GITHUB_APP_ID` | agent | - | The App ID of the GitHub App you created for one repository. See the setup guide, Pre-flight.   |
| `AB_WORKFLOW_SECRET` | agent | (secret) | Generated for you. Signs the messages the agent queues in Postgres. Leave it as is.                      |
| `AI_GATEWAY_API_KEY` | agent | (secret) | Your Vercel AI Gateway API key, from your team's AI Gateway tab under API Keys. The team needs credits.  |
| `TELEGRAM_BOT_TOKEN` | agent | (secret) | - |
| `LINEAR_CLIENT_SECRET` | agent | (secret) | - |
| `SLACK_SIGNING_SECRET` | agent | (secret) | - |
| `LINEAR_WEBHOOK_SECRET` | agent | (secret) | - |
| `WORKFLOW_POSTGRES_URL` | agent | - | Points the agent's workflow store at this template's Postgres. Leave it as is.    |
| `WORKFLOW_TARGET_WORLD` | agent | @workflow/world-postgres | Makes the workflow store use Postgres. Leave it as is. |
| `AB_GITHUB_APP_PRIVATE_KEY` | agent | - | That GitHub App's private key: the whole downloaded .pem file. |
| `TELEGRAM_WEBHOOK_SECRET_TOKEN` | agent | (secret) | - |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/eve/v1/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, Python, Shell, HTML, Astro, CSS, Dockerfile

[View on Railway →](https://railway.com/deploy/agent-blueprint-railway)
