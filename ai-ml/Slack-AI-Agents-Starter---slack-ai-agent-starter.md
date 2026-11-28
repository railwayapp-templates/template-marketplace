# Deploy Slack AI Agents Starter on Railway

Run Slack AI agents with OpenAI, Claude, or Gemini and file support.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/slack-ai-agent-starter)

## About

Run a Slack bot with OpenAI, Claude, or Gemini. Choose the model, instructions, and API key in Railway. Start with a demo reply to check the Slack connection before adding a model.

The template gives one Slack app a public HTTPS endpoint and a private PostgreSQL database. The worker queues replies in the original thread, respects Slack rate limits, and recovers queued work after a restart.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| slack-ai-agent-starter | [DYanis/slack-ai-agent-starter](https://github.com/DYanis/slack-ai-agent-starter) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | slack-ai-agent-starter | 3000 | HTTP port for the Slack endpoint and readiness check. |
| `AI_MODEL` | slack-ai-agent-starter | - | Enter a text model ID for the selected provider. |
| `AI_PROVIDER` | slack-ai-agent-starter | - | Set openai, claude, or gemini. Leave blank for the demo reply. |
| `DATABASE_URL` | slack-ai-agent-starter | - | Private PostgreSQL connection supplied by the template. |
| `SLACK_APP_ID` | slack-ai-agent-starter | - | Slack app ID from Basic Information. |
| `SLACK_TEAM_ID` | slack-ai-agent-starter | - | ID of the Slack workspace where the app is installed. |
| `GEMINI_API_KEY` | slack-ai-agent-starter | (secret) | Required for Gemini. Enter your own Gemini API key. |
| `OPENAI_API_KEY` | slack-ai-agent-starter | (secret) | Required for OpenAI. Enter your own OpenAI API key. |
| `AI_INSTRUCTIONS` | slack-ai-agent-starter | - | Tell the model how to reply. Use service Variables for multiple lines. |
| `SLACK_BOT_TOKEN` | slack-ai-agent-starter | (secret) | Installed bot token from OAuth & Permissions. |
| `ANTHROPIC_API_KEY` | slack-ai-agent-starter | (secret) | Required for Claude. Enter your own Anthropic API key. |
| `SLACK_FILES_ENABLED` | slack-ai-agent-starter | true | Send supported files from Slack direct messages and bot mentions to the selected AI provider. Requires files:read in Slack. Set to false for text only. |
| `SLACK_SIGNING_SECRET` | slack-ai-agent-starter | (secret) | Signing secret from the Slack app’s Basic Information. |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/health/ready`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** JavaScript, TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/slack-ai-agent-starter)
