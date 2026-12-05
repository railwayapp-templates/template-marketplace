# Deploy ChatGPT-on-WeChat on Railway

CowAgent AI assistant: web console, WeChat, Feishu, Telegram, any LLM.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wechat)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/wechat?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=wechat)

[CowAgent](https://github.com/zhayujie/CowAgent), the project formerly called ChatGPT-on-WeChat, is an open-source AI assistant and agent. It chats, plans tasks, runs tools and skills, remembers what you tell it, and answers you in a web console or on the messaging apps you already use: WeChat, Feishu, DingTalk, WeCom, Telegram, Slack and Discord. It works with OpenAI, Claude, DeepSeek, Gemini, Qwen, Kimi, GLM and any OpenAI-compatible API. This template runs CowAgent 2.3.0 on Railway as one service, behind a generated password, with a volume that keeps its settings, memory and chats across redeploys.

This is a community template, not made or supported by the CowAgent project. It is not affiliated with Tencent, WeChat or OpenAI.

The web console and the agent run in one container on your Railway domain. Nothing else is needed.

**Sign in:** open your Railway domain and enter `WEB_PASSWORD`, which the template generates. Find it in the service's **Variables** tab. To change it, edit the variable there, not in the console: the variable is applied on every boot and wins over a password saved in the console.

**Add a model:** set one provider key in the template (`OPEN_AI_API_KEY`, `CLAUDE_API_KEY`, `DEEPSEEK_API_KEY`, `GEMINI_API_KEY`, `DASHSCOPE_API_KEY`, `MOONSHOT_API_KEY` or `ZHIPU_AI_API_KEY`) and `MODEL`, or leave them empty and add providers later under **Settings** in the console. With no key the console still opens; the agent answers once a model is set. For OpenRouter or another OpenAI-compatible service, use `OPEN_AI_API_KEY` with its base URL in `OPEN_AI_API_BASE`, or add it as a custom provider in the console.

**Connect a channel:** the web console works right away. Other channels are connected from the console or with `CHANNEL_TYPE` plus that channel's settings:

- Telegram, Slack, Discord, Feishu, DingTalk and WeCom bots use official bot APIs and work from a server.
- Personal WeChat (`weixin`) logs in by QR code as your own account. WeChat often blocks or limits logins from datacenter addresses like Railway's, so expect it to fail or get your account flagged. Use a WeCom bot or a WeChat Official Account for anything that matters.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CowAgent | [two-workspaces/cowagent](https://github.com/two-workspaces/cowagent) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for schedules and timestamps. |
| `PORT` | 9899 | Port of the web console. Do not change. |
| `MODEL` | - | Default model, e.g. gpt-4o, claude-sonnet-5-5, deepseek-flash, gemini-3.7-flash. Empty uses CowAgent's default (deepseek-flash). You can also switch models in the console. |
| `COW_LANG` | auto | Interface and reply language: auto, en or zh. |
| `CHANNEL_TYPE` | - | Optional. Channels to run, comma-separated: web, telegram, slack, discord, feishu, dingtalk, wecom_bot, weixin... Empty runs the web console only. Channels can also be connected from the console. |
| `COW_DATA_DIR` | /home/agent/cow/.cow | Where config.json, logs and credentials live. Kept on the volume. Do not change. |
| `WEB_PASSWORD` | (secret) | Password for the web console. The console only listens publicly while this is set, so keep it. |
| `CLAUDE_API_KEY` | (secret) | Optional. Anthropic API key. |
| `GEMINI_API_KEY` | (secret) | Optional. Google Gemini API key. |
| `OPEN_AI_API_KEY` | (secret) | Optional. OpenAI key, or the key for any OpenAI-compatible API (OpenRouter, One API, a local gateway) together with OPEN_AI_API_BASE. |
| `DEEPSEEK_API_KEY` | (secret) | Optional. DeepSeek API key (the default model uses it). |
| `MOONSHOT_API_KEY` | (secret) | Optional. Moonshot (Kimi) API key. |
| `OPEN_AI_API_BASE` | - | Optional. Base URL for an OpenAI-compatible API, e.g. https://openrouter.ai/api/v1. Empty uses OpenAI. A value here overrides what you save in the console on every boot. |
| `ZHIPU_AI_API_KEY` | (secret) | Optional. Zhipu (GLM) API key. |
| `DASHSCOPE_API_KEY` | (secret) | Optional. Alibaba DashScope (Qwen) API key. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/agent/cow`

**Category:** AI/ML · **Languages:** Dockerfile

[View on Railway →](https://railway.com/deploy/wechat)
