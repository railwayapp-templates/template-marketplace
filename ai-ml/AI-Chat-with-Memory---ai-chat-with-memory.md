# Deploy AI Chat with Memory on Railway

Next.js AI chat with history, long-term memory and limits on Upstash Redis.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ai-chat-with-memory)

## About

A Next.js chat app that remembers its users. Chats are saved and listed in a sidebar, the assistant stores facts about each user and recalls them in new chats, tool results are cached, and messages are rate limited. Everything runs on one Upstash Redis database through Upstash AgentKit for the Vercel AI SDK.

The template deploys one Next.js service from the `examples/railway-ai-chat-memory` folder of [upstash/examples](https://github.com/upstash/examples). Railway builds it with Railpack, starts it with `npm start` and checks `/health` before it goes live. State lives in Upstash Redis, so the service stays stateless and you can redeploy or scale it without losing chats or memories. There is no login: each browser gets a random user id in an httpOnly cookie, and chats and memories are scoped to it.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| AI Chat with Memory | [upstash/examples](https://github.com/upstash/examples) (root: /examples/railway-ai-chat-memory) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port the app listens on. Matches the public domain's target port. |
| `OPENAI_MODEL` | gpt-5.4-mini | OpenAI model id for the chat. |
| `OPENAI_API_KEY` | (secret) | Your OpenAI API key, from platform.openai.com/api-keys. Used for the chat model. |
| `UPSTASH_REDIS_REST_URL` | - | REST URL of your Upstash Redis database. Create a free database at console.upstash.com and copy it from the REST API section. |
| `UPSTASH_REDIS_REST_TOKEN` | (secret) | REST token of the same Upstash Redis database, from the REST API section of its page on console.upstash.com. |

## Configuration

- **Start command:** `npm start`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, JavaScript

[View on Railway →](https://railway.com/deploy/ai-chat-with-memory)
