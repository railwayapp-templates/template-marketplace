# Deploy botmux on Railway

Feishu and Lark bot running Claude Code, Codex and OpenCode in each chat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/botmux)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/botmux?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=botmux)

[botmux](https://github.com/deepcoldy/botmux) connects Feishu and Lark chats to AI coding CLIs. Every direct message, group or topic thread gets its own live Claude Code, Codex or OpenCode session: you type in the chat, the agent works in a real terminal on the server, and its output streams back into the chat as cards. It adds a web dashboard, scheduled tasks, webhook and API triggers, and a browser terminal for each session. This template runs botmux 3.59.19 on Railway with Claude Code, Codex and OpenCode installed, a token-protected dashboard, and a volume that keeps bots, sessions, CLI logins and projects across redeploys.

This is a community template, not made or supported by the botmux project. It is not affiliated with ByteDance, Feishu, Lark, Anthropic or OpenAI.

botmux, its dashboard and the coding CLIs run in one container. Each bot keeps a long-lived WebSocket connection to Feishu or Lark, so you don't need a callback URL or event subscription URL.

**Open the dashboard:** go to `https://YOUR-DOMAIN/?t=DASHBOARD_TOKEN`, using the token from the service's **Variables** tab. The browser keeps a cookie, so the plain domain works after that. Without the token, the dashboard shows nothing: sessions, groups, settings and the host terminal all need it. To sign everyone out, change `DASHBOARD_TOKEN` and redeploy.

**Add a bot.** There are two ways to do it:

- **From the dashboard.** Click **Create bot** and scan the QR code with the Feishu app. botmux creates the Feishu app for you and makes you its owner.
- **From your own app.** Create a custom app in the [Feishu](https://open.feishu.cn/app) or [Lark](https://open.larksuite.com/app) developer console. Turn on the bot feature, grant the permissions in [botmux's guide](https://deepcoldy.github.io/botmux/en/quickstart), and choose **long connection** for event delivery. Then set these variables:
  - `FEISHU_APP_ID` and `FEISHU_APP_SECRET`;
  - `FEISHU_DOMAIN`: `feishu` for China, `lark` for international;
  - `FEISHU_OWNER`: your work email or phone.

  The pair is checked on every boot. If Feishu rejects it, the bot is set aside and the deploy logs say what to fix. The dashboard keeps running, so the service never crash-loops on a bad secret.

**Set `FEISHU_OWNER`.** Without it, a bot runs in botmux's open mode: anyone in your organisation who can see the app can start sessions and run commands on this server.

**Sign in the coding CLIs.** Use either a variable or a shell:

- **Claude Code:** `ANTHROPIC_API_KEY`, or `CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token` for a Claude subscription.
- **Codex:** `OPENAI_API_KEY`, which signs Codex in on every boot. For a ChatGPT plan, run `railway ssh` and then `codex login --device-auth`.
- **OpenCode:** `OPENROUTER_API_KEY`, `ANTHROPIC_API_KEY` or `OPENAI_API_KEY`. You can also run `opencode auth login` in a shell.

Logins done in a shell are saved on the volume. They survive redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| botmux | [two-workspaces/botmux](https://github.com/two-workspaces/botmux) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 7891 | Port the botmux dashboard listens on. Do not change. |
| `BOT_CLI` | claude-code | Coding CLI for the bot added from FEISHU_APP_ID: claude-code, codex or opencode. Used when the bot is first added; change it later in the dashboard. |
| `FEISHU_OWNER` | - | Optional but recommended. Your work email or phone in Feishu/Lark (comma-separate several). Only these users can use the bot; empty means anyone who can see the app. |
| `FEISHU_APP_ID` | - | Optional. App ID (cli_...) of your Feishu/Lark custom app. Leave empty to create the bot from the dashboard's Create bot button instead. |
| `FEISHU_DOMAIN` | feishu | feishu for Feishu (open.feishu.cn, China) or lark for Lark (open.larksuite.com, international). |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key; Codex is signed in with it on every boot (OpenCode can use it too). Or run `codex login --device-auth` over railway ssh. |
| `DASHBOARD_TOKEN` | (secret) | Dashboard login token, generated for you. Open https://YOUR-DOMAIN/?t=TOKEN once and the browser stays signed in. Change it to sign everyone out. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key for Claude Code (and OpenCode). Or log in with a Claude subscription over railway ssh. |
| `FEISHU_APP_SECRET` | (secret) | Optional. App Secret of the same app. Both are checked on every boot; a rejected pair is logged and the dashboard keeps running. |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter key for OpenCode, which can then use any OpenRouter model. |
| `CLAUDE_CODE_OAUTH_TOKEN` | (secret) | Optional. Claude subscription token from `claude setup-token` on your own machine, instead of an API key. |

## Configuration

- **Healthcheck:** `/__health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** JavaScript, Shell, Dockerfile, Python

[View on Railway →](https://railway.com/deploy/botmux)
