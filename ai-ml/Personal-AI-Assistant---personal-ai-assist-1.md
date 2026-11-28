# Deploy Personal AI Assistant on Railway

An open source AI assistant you text, with a computer of its own

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/personal-ai-assist-1)

## About

An open source personal AI assistant you can text. Message it on Telegram or iMessage and it searches the web, works on a computer of its own and sends files back to you.

Sign in, a paid plan and error tracking are already set up, so you start from a working product and change whatever you like.

[Watch it being built on YouTube](https://www.youtube.com/watch?v=5B1FGk3CMyg)

The template deploys one service from the [public repository](https://github.com/code-with-antonio/ai-personal-assistant): a Hono server that receives the Telegram and iMessage webhooks. It checks each message, links the sender to an account, checks their plan and passes the message to the agent on Trigger.dev. Everything else is a managed service you connect with a key.

| Service         | What it does here                                | Needed   |
| --------------- | ------------------------------------------------ | -------- |
| **Clerk**       | Sign in and Billing for the Pro plan             | Yes      |
| **Neon**        | Postgres for linked accounts and the AI Gateway  | Yes      |
| **Trigger.dev** | Runs the chat agent and the account linking task | Yes      |
| **Telegram**    | A bot from @BotFather                            | Yes      |
| **Daytona**     | One cloud sandbox per user                       | Yes      |
| **Firecrawl**   | Web search, scraping and structured data         | Yes      |
| **Linq**        | iMessage                                         | Optional |
| **Sentry**      | Errors, logs, traces and AI monitoring           | Optional |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Personal AI Assistant | [code-with-antonio/ai-personal-assistant](https://github.com/code-with-antonio/ai-personal-assistant) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the server listens on. Leave as 8080 |
| `SENTRY_DSN` | - | Sentry DSN for errors, traces and logs. Leave empty to turn Sentry off |
| `DATABASE_URL` | - | Neon pooled Postgres connection string, used to look up linked accounts |
| `CLERK_SECRET_KEY` | (secret) | Clerk secret key, from the Clerk dashboard under API keys |
| `TRIGGER_SECRET_KEY` | (secret) | Production secret key of your own Trigger.dev project |
| `LINQ_API_V3_API_KEY` | (secret) | Linq API key, for iMessage. Leave empty to skip iMessage |
| `LINQ_WEBHOOK_SECRET` | (secret) | Linq webhook signing secret. Leave empty to skip iMessage |
| `CLERK_PUBLISHABLE_KEY` | - | Clerk publishable key, from the Clerk dashboard under API keys |
| `TELEGRAM_WEBHOOK_SECRET` | (secret) | A random string you choose. Pass the same value as secret_token to Telegram's setWebhook |
| `TRIGGER_LINQ_WEBHOOK_URL` | - | URL of the production linq webhook endpoint in Trigger.dev. Leave empty to skip iMessage |
| `TRIGGER_LINQ_WEBHOOK_SECRET` | (secret) | Secret of the production linq webhook endpoint in Trigger.dev. Leave empty to skip iMessage |
| `TRIGGER_TELEGRAM_WEBHOOK_URL` | - | URL of the production telegram webhook endpoint in Trigger.dev |
| `TRIGGER_TELEGRAM_WEBHOOK_SECRET` | (secret) | Secret of the production telegram webhook endpoint in Trigger.dev |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, Shell, Astro, JavaScript, HTML, Vue

[View on Railway →](https://railway.com/deploy/personal-ai-assist-1)
