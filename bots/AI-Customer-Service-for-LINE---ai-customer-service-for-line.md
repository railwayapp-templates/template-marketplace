# Deploy AI Customer Service for LINE on Railway

AI chatbot for LINE Official Accounts that answers from your shop info

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-customer-service-for-line)

## About

AI Customer Service for LINE answers your customers on a LINE Official Account, using only the shop facts you write (hours, prices, FAQ). When it doesn't know, it tells the customer to ask for a human, then push-notifies you and stays quiet so you can take over. Built for small shops in Taiwan, Japan and Thailand, where LINE is the main way customers message a business.

This template runs one small Node.js service with zero dependencies. LINE sends each customer message to its `/webhook` endpoint; the service checks LINE's signature, asks the AI model you chose (Google Gemini, OpenAI or Anthropic Claude, with your own API key), and replies through the LINE Messaging API. Replies don't count toward LINE's monthly message quota. There is no database: recent conversation turns live in memory, and message text is never logged. It fits the Railway Free plan; the service sleeps when idle and wakes on the next message.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| line-ai-cs | [nedctw/line-ai-cs](https://github.com/nedctw/line-ai-cs) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `SHOP_INFO` | - | Everything the bot may say: hours, address, menu and prices, booking rules, FAQ. The bot answers only from this text and never invents prices or hours. You can edit it anytime (or use SHOP_INFO_URL to load a public text URL instead). |
| `SHOP_NAME` | - | Your shop's name, used in replies. Example: Little Flower Cafe |
| `AI_API_KEY` | (secret) | Your API key for the provider in AI_PROVIDER. Gemini (free tier available): https://aistudio.google.com/apikey |
| `AI_PROVIDER` | gemini | gemini (default, cheapest, has a free tier), openai or anthropic. Optionally set AI_MODEL to override the default model. |
| `OWNER_USER_IDS` | - | Optional. Your own LINE user ID (LINE Developers Console > Basic settings > Your user ID, starts with U). When a customer asks for a human, the bot push-notifies this ID. Comma-separate several IDs. Each person must have added the account as a friend. |
| `LINE_CHANNEL_SECRET` | (secret) | LINE Developers Console > your Messaging API channel > Basic settings > Channel secret. |
| `LINE_CHANNEL_ACCESS_TOKEN` | (secret) | LINE Developers Console > your Messaging API channel > Messaging API tab > Channel access token (long-lived) > Issue. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Bots · **Languages:** JavaScript

[View on Railway →](https://railway.com/deploy/ai-customer-service-for-line)
