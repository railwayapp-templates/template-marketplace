# Deploy AnyModelBot Personal AI Bots on Any Model on Railway

Your own open-source AI bots with memory, background tasks and chat apps.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/anymodelbot-v01-personal-ai-bots-on-any-)

## About

AnyModelBot is an open-source (MIT) app for personal AI bots. Each bot has its own persona, model, workspace and memory, works on tasks in the background and answers you in the browser or in Telegram, Slack, Discord, Feishu or WeChat. This community template runs AnyModelBot v0.1.23 as an always-on server, protected by an access token from the first minute.

AnyModelBot is built local-first: a Node.js server with a web console, SQLite, a bundled model gateway and an agent runtime that runs commands and edits files in each bot's workspace. Upstream publishes a Docker image for servers; this template uses it unchanged and adds a small start wrapper for Railway. Chats, memory, workspaces, channel tokens and model keys live on a Railway volume at `/data`. The console only answers requests that carry the generated access token. On a server, rules, background tasks and chat channels keep working when your computer is off.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AnyModelBot | [baranberkay96/anymodelbot-railway](https://github.com/baranberkay96/anymodelbot-railway) (branch: main) (root: /services/anymodelbot) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for scheduled rules and quiet hours, e.g. Europe/Berlin or America/New_York. |
| `PORT` | 3600 | Port the AnyModelBot console listens on. Railway's healthcheck and the public domain use it; keep 3600. |
| `AMB_LANG` | en | Language of the console and of bot system messages: en, zh-CN, ja, ko or ru. Can be changed later in Settings. |
| `XAI_API_KEY` | (secret) | Optional. Your xAI API key; connected to AnyModelBot at start. |
| `AMB_UI_TOKEN` | (secret) | Console access token, generated at deploy (24+ letters or digits). Every request needs it; changing it signs out all browsers. |
| `AMB_LOGIN_URL` | (secret) | Sign-in link: open it once per browser, the token then lives in a cookie. Keep it private. |
| `GEMINI_API_KEY` | (secret) | Optional. Your Google AI Studio (Gemini) API key; connected to AnyModelBot at start. |
| `OPENAI_API_KEY` | (secret) | Optional. Your OpenAI API key; connected to AnyModelBot at start (requests go straight to OpenAI). |
| `MISTRAL_API_KEY` | (secret) | Optional. Your Mistral API key; connected to AnyModelBot at start. |
| `DEEPSEEK_API_KEY` | (secret) | Optional. Your DeepSeek API key; connected to AnyModelBot at start. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Your Anthropic API key; connected to AnyModelBot at start (requests go straight to Anthropic). |

## Configuration

- **Healthcheck:** `/amb/botapp/kit/kit.css`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** anymodelbot, ai-agents, ai-bots, personal-assistant, telegram-bot · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/anymodelbot-v01-personal-ai-bots-on-any-)
