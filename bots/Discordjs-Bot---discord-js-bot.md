# Deploy Discord.js Bot on Railway

JavaScript Discord bot starter (discord.js v14): slash commands, AI chat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discord-js-bot)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/discord-js-bot?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=discord-js-bot)

A [Discord bot in JavaScript](https://github.com/two-workspaces/discord-js-bot) that is running a minute after you paste its token: slash commands, buttons, answers to mentions and direct messages, an allowlist, and optional AI chat through any OpenAI-compatible API (OpenAI, OpenRouter, Groq, DeepSeek, a self-hosted model). It's one short file built on [discord.js](https://discord.js.org) v14, meant to be ejected and made your own.

The bot keeps one outgoing connection to Discord's gateway, so it needs no public domain, webhook or certificate. One small Node.js service, no database.

- It uses no privileged intents, so there is nothing to switch on in the Developer Portal. Discord still gives a bot the text of direct messages and of messages that mention it, and slash commands need no intent at all.
- Without an AI key it echoes what you send, so you can see it working first.
- With `OPENAI_API_KEY` set it chats with the model, keeping the last 20 messages of each channel as context.
- A missing or wrong token, a name in the allowlist or Discord being unreachable at start doesn't crash-loop the service: the bot waits or retries and says in its logs what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| discord-js-bot | [two-workspaces/discord-js-bot](https://github.com/two-workspaces/discord-js-bot) (root: /) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ALLOWED_IDS` | - | Optional. Comma-separated Discord user IDs or server IDs allowed to chat (run /id to get them). Empty = anyone - set it before adding an AI key. |
| `OPENAI_MODEL` | gpt-4o-mini | Model name at that API, e.g. openai/gpt-4o-mini on OpenRouter |
| `DISCORD_TOKEN` | (secret) | Bot token from the Discord Developer Portal (your app > Bot > Reset Token) |
| `SYSTEM_PROMPT` | You are a helpful assistant in a Discord server. Keep answers short. | The bot's personality and instructions for the AI |
| `OPENAI_API_KEY` | (secret) | Optional. Any OpenAI-compatible API key turns the bot into an AI chat bot. Empty = echo bot. |
| `OPENAI_BASE_URL` | https://api.openai.com/v1 | API base URL. OpenRouter: https://openrouter.ai/api/v1, Groq: https://api.groq.com/openai/v1, DeepSeek: https://api.deepseek.com |

**Category:** Bots · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/discord-js-bot)
