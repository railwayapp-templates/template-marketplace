# Deploy SocialTracker on Railway

Run your social media without getting stuck in it: free, self-hosted

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/social-tracker-bot)

## About

SocialTracker is a free, self-hosted Telegram bot for people who want to run their social media without getting stuck in it. It takes over what isn't the content but needs regular attention: your audience on Telegram, YouTube, Instagram, LinkedIn and GitHub in one report, signs of a hijack, your security emails and your address in data breaches, the links in your profiles and any link you send it to check, risky comments in your channel's discussion, and how people and AI assistants find you. It never writes or publishes anything, and it stays quiet while things are fine.

It is a personal tool, shared as is: free and open source (MIT), and its author uses it every day. It is not a supported service — you set it up yourself, and the repository has a step-by-step guide for that. If enough people need it, a hosted version with nothing to install may follow.

The template deploys one service built from the open-source repository, with a volume at `/app/data` for its SQLite database. You fill in one field: the bot token from @BotFather. Then you send the bot `/start` in Telegram — the first person to do so becomes its owner, and the bot answers nobody else. Every network is optional and is connected in the chat with buttons: the bot checks each value and starts collecting without a restart. The bot speaks English or Russian and picks the language from your Telegram at the first `/start`. It needs no public domain.

Three parts need more than the token: the comment check uses your own Claude API key, billed by Anthropic for every comment it checks; the weekly email breach check needs a paid Have I Been Pwned key (from $4.39 a month); and the security-email alerts need a separate setup described in the guide. The link check works with no key at all, and asks Google's, Yandex's, URLhaus's and VirusTotal's databases with free ones.

What it costs: the bot is free; only the hosting costs money, and where it runs is your choice. On your own server it runs for free from the Docker image below; Railway is simply the easiest to launch. Railway's trial gives $5 for 30 days without a card — the full trial needs a GitHub account Railway can verify, and in the limited one the bot can't keep its connection to Telegram (the [setup guide](https://github.com/morgunovtech/social-tracker-bot/blob/main/docs/SETUP.en.md) says what to do). After the trial the Hobby plan is $5 a month with $5 of usage included and needs a payment card.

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
