# Deploy Channel Keeper on Railway

Telegram channel bot: captcha, anti-spam, scheduled posts and RSS feeds

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/channel-keeper)

## About

Channel Keeper is a free, open-source Telegram bot that keeps your channel clean: captcha and spam cleanup in comments, posts from a private chat, YouTube / RSS / Google News feeds, optional AI.

One small Python service: a bot token and a volume at /data.

1. @BotFather → /newbot → copy the token.
2. Paste it into BOT_TOKEN → Deploy.
3. Make the bot an admin: channel — Post messages; group — Delete messages, Ban users.
4. In Telegram: your bot → /setup → pick the channel and the group.
5. Send the bot any text → Publish now.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| channel-keeper | [kostyaklever-design/channel-keeper](https://github.com/kostyaklever-design/channel-keeper) | Database |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `ADMIN_IDS` | - | Optional: your Telegram user id (ask @userinfobot) — locks the owner before /setup |
| `BOT_TOKEN` | (secret) | Bot token from @BotFather. (хххх:xxxxxxxx) |

## Configuration

- **Volume:** `/data`

**Category:** Bots · **Languages:** Python, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/channel-keeper)
