# Deploy Hob on Railway

Chat with an AI assistant that runs real work as jobs on your server.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hob-ai-assistant)

## About

![Hob logo](https://raw.githubusercontent.com/FFatTiger/hob/main/web/public/icons/icon-192.png)

Hob is an open source **self-hosted personal AI assistant** that does real work, not just chat. You talk to it in a web app; it handles small requests on the spot and hands longer work to background jobs that run shell commands, scripts and git on your server, then reports the result back into the conversation. Your rules decide which actions wait for your approval. Hob works with Anthropic, OpenAI, Google, DeepSeek, OpenRouter and any OpenAI- or Anthropic-compatible API using your own keys. It is MIT licensed, single-user, and a young project with releases every few days; v1.6.0 shipped in November 2026. **The interface is currently Chinese-only.** This template runs Hob 1.5.0 on Railway with a generated password and a persistent volume. ChatGPT Plus costs $20/month. Hob on Railway costs about $5/month plus the model tokens you use.

---

Chat assistants answer questions, but most real tasks need something to keep working after you close the tab: checking a site every morning, fixing a script, summarizing a folder of documents. Hob runs on a server you control, so jobs keep going in the background and you come back to results.

**Assistants with duties.** Each assistant has its own duties, rules, skills and schedules. The main assistant delegates requests that belong to another assistant and offers to create a dedicated one when similar requests keep coming up.

**Background jobs.** Larger requests become jobs. A job card shows the live transcript, lets you add instructions or stop the job, and drops the result back into the chat.

**Approval rules.** Global and per-assistant rules say which actions need your confirmation. When you approve something, you can save it as a rule so it isn't asked again.

**Routines.** Schedules can carry a check script that runs first. If nothing changed, no model call happens; if something did, the assistant takes over.

**Skills.** When a job finds an approach worth keeping, it writes it up as a versioned skill that later jobs receive.

**Knowledge, search and MCP.** Knowledge bases with citations, web search through SearXNG, Exa, Tavily, Brave and others, and MCP servers you configure.

**Phone ready.** Add Hob to your home screen and get push notifications when a decision is needed or a job fails.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| hob | `ghcr.io/onepush-dev/hob:1.5.0-r3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOB_PASSWORD` | (secret) | Web sign-in password, generated per deploy; Hob hashes it into /data on first start (later edits have no effect). |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hob-ai-assistant)
