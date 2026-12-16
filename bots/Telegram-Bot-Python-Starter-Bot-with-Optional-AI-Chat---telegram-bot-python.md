# Deploy Telegram Bot Python | Starter Bot with Optional AI Chat on Railway

Python Telegram bot starter: commands, buttons, optional AI replies

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/telegram-bot-python)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/telegram-bot-python?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=telegram-bot-python)

A [Python Telegram bot](https://github.com/two-workspaces/telegram-bot) that is running a minute after you paste its token: commands, inline buttons, a user allowlist, and optional AI chat through any OpenAI-compatible API (OpenAI, OpenRouter, Groq, DeepSeek, a self-hosted model). It's one short file built on [python-telegram-bot](https://python-telegram-bot.org), meant to be ejected and made your own.

The bot uses long polling: it asks Telegram for new messages, so it needs no public domain, webhook or certificate. One small service, no database.

- Without an AI key it echoes what you send, so you can see it working first.
- With `OPENAI_API_KEY` set it chats with the model, keeping the last 20 messages of each chat as context.
- A missing or wrong token doesn't crash-loop the service: the bot waits and says in its logs what to fix.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| telegram-bot | [two-workspaces/telegram-bot](https://github.com/two-workspaces/telegram-bot) (root: /) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `OPENAI_MODEL` | gpt-4o-mini | Model name at that API, e.g. openai/gpt-4o-mini on OpenRouter |
| `SYSTEM_PROMPT` | You are a helpful assistant in a Telegram chat. Keep answers short. | The bot's personality and instructions for the AI |
| `OPENAI_API_KEY` | (secret) | Optional. Any OpenAI-compatible API key turns the bot into an AI chat bot. Empty = echo bot. |
| `OPENAI_BASE_URL` | https://api.openai.com/v1 | API base URL. OpenRouter: https://openrouter.ai/api/v1, Groq: https://api.groq.com/openai/v1, DeepSeek: https://api.deepseek.com |
| `ALLOWED_USER_IDS` | - | Optional. Comma-separated Telegram user IDs allowed to chat (send /id to the bot to get yours). Empty = anyone - set it before adding an AI key. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Bot token from @BotFather in Telegram (/newbot) |

**Category:** Bots · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/telegram-bot-python)
