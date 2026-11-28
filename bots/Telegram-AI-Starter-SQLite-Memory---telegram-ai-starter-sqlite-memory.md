# Deploy Telegram AI Starter — SQLite Memory on Railway

Private Telegram AI bot with persistent memory and daily limits

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/telegram-ai-starter-sqlite-memory)

## About

A private Telegram AI assistant with persistent conversation memory, an explicit user allowlist, and daily request limits. Bring your own Telegram bot token and a Chat Completions-compatible AI provider. Written in Python using only the standard library.

The template creates one bot service and a persistent volume mounted at /data for SQLite. Supply TELEGRAM_BOT_TOKEN, AI_API_KEY, AI_BASE_URL, AI_MODEL and ALLOWED_USER_IDS when deploying. Use a dedicated Telegram bot without an existing webhook. Run one replica and keep sleeping disabled for long polling. Hosting and model usage are billed separately. Request limits are not currency spending caps.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| telegram-ai-starter | [s2990341-ui/telegram-ai-starter](https://github.com/s2990341-ui/telegram-ai-starter) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `AI_MODEL` | - | Exact provider model ID supporting Chat Completions and max_tokens. |
| `DATA_DIR` | /data | SQLite directory. Keep /data to match the attached persistent volume. |
| `AI_API_KEY` | (secret) | Your AI provider API key. Use your own key and set provider spending limits. |
| `AI_BASE_URL` | - | HTTPS API base URL without /chat/completions, including /v1 if required. |
| `DAILY_LIMIT` | 30 | Maximum attempted AI requests per user per UTC day. Positive integer. |
| `SYSTEM_PROMPT` | Be helpful and concise. Reply in the user language. | Instructions controlling the assistant tone and behavior. |
| `ALLOWED_USER_IDS` | - | Comma-separated positive numeric Telegram user IDs allowed to use this bot. |
| `GLOBAL_DAILY_LIMIT` | 300 | Maximum attempted AI requests across all users per UTC day. Positive integer. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Token for a dedicated Telegram bot from BotFather; no active webhook. |

## Configuration

- **Volume:** `/data`

**Category:** Bots · **Languages:** Python, Dockerfile

[View on Railway →](https://railway.com/deploy/telegram-ai-starter-sqlite-memory)
