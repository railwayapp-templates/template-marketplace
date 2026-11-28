# Deploy Social Tracker Bot on Railway

A personal tool, shared as is: followers + account security in Telegram

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/social-tracker-bot)

## About

Social Tracker Bot is a self-hosted Telegram bot for your own social accounts: followers on Telegram, YouTube, Instagram and LinkedIn, the life of your channel, and the accounts' security — hijack signs, security emails, risky comments — plus a weekly report on how people and AI assistants find you. It stays quiet while things are fine.

It is a personal tool, shared as is: free and open source (MIT), and its author uses it every day. It is not a supported service — you set it up yourself, and the repository has a step-by-step guide for that. If enough people need it, a hosted version with nothing to install may follow.

The template deploys one service built from the open-source repository, with a volume at `/app/data` for its SQLite database. You fill in one field: the bot token from @BotFather. Then you send the bot `/start` in Telegram — the first person to do so becomes its owner, and the bot answers nobody else. Every network is optional and is connected in the chat with buttons: the bot checks each value and starts collecting without a restart. The bot speaks English or Russian and picks the language from your Telegram at the first `/start`. It needs no public domain.

Two parts need more than the token: the comment check uses your own Claude API key, billed by Anthropic for every comment it checks, and the security-email alerts need a separate setup described in the guide.

What it costs: Railway's trial gives $5 for 30 days without a card; after that the Hobby plan is $5 a month with $5 of usage included and needs a payment card. The same bot runs for free on your own server from the Docker image below.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| social-tracker-bot | [morgunovtech/social-tracker-bot](https://github.com/morgunovtech/social-tracker-bot) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `BOT_TOKEN` | (secret) | The token from @BotFather: digits, a colon and about 35 letters (123456789:AAH…). The only field you fill in — the networks are connected in the chat. |

## Configuration

- **Volume:** `/app/data`

**Category:** Bots · **Languages:** Python, JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/social-tracker-bot)
