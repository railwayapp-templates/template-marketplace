# Deploy Hermes Agent 1.0 with Desktop (Webapp + Agent Screen) on Railway

Hermes 1.0 in your browser with its own desktop: watch it work, take over

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-agent-10-with-desktop-webapp-agen)

## About

[Hermes Agent](https://github.com/NousResearch/hermes-agent) by Nous Research is an open source AI agent that remembers what it learns, writes its own skills, runs routines on a schedule and talks to you in the browser, Telegram, Discord or Slack. This template runs **Hermes 1.0** on Railway with two things most Hermes templates do not have: the new **Webapp**, the full Hermes Desktop workspace in your browser, and an **Agent Screen**, a Linux desktop of its own that the agent uses for `computer_use` and a real browser while you watch.

The template runs the official `nousresearch/hermes-agent:v1.0.2-desktop` image as one Railway service. The Hermes gateway serves the Webapp over Railway's HTTPS domain, behind a username and a generated password. Everything the agent keeps (memory, skills, chats, routines, settings and browser logins) lives on a volume at `/opt/data`, so it survives restarts and redeploys.

The `-desktop` image adds TigerVNC, Xfce and a headed Chromium. When the agent needs a computer, Hermes starts a desktop inside the container and streams it to the Agent Screen pane of the Webapp. You see every click, and when the agent reaches a login, a 2FA prompt or a CAPTCHA you press **Take over**, do that step yourself, then **Hand back** and the agent continues with the session you signed in to.

### How this template differs

Other Hermes templates on Railway run the legacy web dashboard, which Nous Research has deprecated and is removing, and they use the slim image without a display. This one runs the 1.0 Webapp (chats, agents, routines, skills, memory graph and settings in one workspace) and the desktop image, with the screen set to start on its own and the agent's browser shown on it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hermes Agent | `nousresearch/hermes-agent:v1.0.2-desktop` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `TZ` | UTC | Time zone for routines and timestamps, for example Europe/Berlin. |
| `PORT` | 9120 | Port of the Webapp. Railway routes your domain here. Do not change. |
| `BROWSER_HEADED` | true | Show the agent's browser on its desktop so you can watch it work. |
| `OPENAI_API_KEY` | (secret) | Optional. OpenAI API key, to use GPT models. |
| `ANTHROPIC_API_KEY` | (secret) | Optional. Anthropic API key, to use Claude models. |
| `SCREEN_AUTO_START` | true | Start the agent's desktop automatically the first time it uses the computer or browser. |
| `OPENROUTER_API_KEY` | (secret) | Optional. OpenRouter key for the model. You can also add any provider in the Webapp under Settings, Providers. |
| `TELEGRAM_BOT_TOKEN` | (secret) | Optional. Telegram bot token from @BotFather, to chat with the agent in Telegram. You can also set it up in the Webapp with a QR code. |
| `HERMES_DASHBOARD_BASIC_AUTH_SECRET` | (secret) | Signs Webapp sessions. Generated for you; changing it signs everyone out. |
| `HERMES_DASHBOARD_BASIC_AUTH_PASSWORD` | (secret) | Webapp login password. Generated for you; copy it from Variables after deploy. |
| `HERMES_DASHBOARD_BASIC_AUTH_USERNAME` | (secret) | Webapp login name. |

## Configuration

- **Start command:** `/opt/hermes/docker/entrypoint-dispatch.sh sh -c 'hermes config set webapp.enabled true >/dev/null && hermes config set webapp.host 0.0.0.0 >/dev/null && hermes config set webapp.port ${PORT:-9120} >/dev/null && hermes config set webapp.public_url https://${RAILWAY_PUBLIC_DOMAIN} >/dev/null && hermes config set bot_desktop.auto_start ${SCREEN_AUTO_START:-true} >/dev/null && hermes config set browser.headed ${BROWSER_HEADED:-true} >/dev/null && exec hermes gateway run'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hermes-agent-10-with-desktop-webapp-agen)
