# Deploy TofsDevOps on Railway

Website monitoring in Telegram that explains what to do in plain words

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tofsdevops)

## About

TofsDevOps is a self-hosted Telegram bot that watches your websites: uptime, SSL, domain and DNS, mail records, broken links, and how search engines and AI assistants see your pages. It fixes what it can, tells you in plain words what to do about the rest, and stays quiet while everything is fine.

The template deploys one service built from the open-source repository, with a volume at `/app/data` for its SQLite database and a public domain for the status page, heartbeats and the feedback widget. You fill in one field: the bot token from @BotFather. Then you send the bot `/start` in Telegram — the first person to do so becomes its owner — and add your first site right in the chat. Every other connection (Cloudflare, GitHub, Search Console, Bing, Yandex, an external watchdog) is optional and is set up in the chat, not in Railway variables. The bot speaks English or Russian and picks the language from your Telegram at the first `/start`. It uses about $2 of resources a month, which the Hobby plan covers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Tofs_DevOps_bot | [morgunovtech/Tofs_DevOps_bot](https://github.com/morgunovtech/Tofs_DevOps_bot) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port the bot listens on. Railway sends its deploy healthcheck here, so keep it at 8080 to match the public domain. |
| `DB_PATH` | /app/data/bot.db | The database lives on the volume at /app/data. Do not change it, or the bot forgets everything at every update. |
| `TRUST_PROXY` | 1 | Railway stands in front of the bot as a proxy: with 1 the feedback widget sees the real addresses of visitors. |
| `TELEGRAM_BOT_TOKEN` | (secret) | The token of your bot from @BotFather in Telegram: digits, a colon, then about 35 letters and digits. Show it to nobody. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`

**Category:** Bots · **Languages:** Python, JavaScript, Shell, CSS, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/tofsdevops)
