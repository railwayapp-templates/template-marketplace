# Deploy Hermes Support Engine on Railway

Self-host an AI support agent with persistent memory. No per-seat fees.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hermes-support-engine)

## About

Hermes is an open-source AI agent framework built for production customer support — persistent
memory across conversations, multi-step tool use, LLM-agnostic design, and native integration
with Chatwoot and helpdesk platforms. Replace per-seat support software with a self-hosted AI
agent that handles tickets, resolves FAQs, and escalates to humans — running 24/7 on your own
infrastructure with no per-seat licensing costs.

![Hermes AI Agent](https://opengraph.githubassets.com/97e67c0384b7aab88e8e998a588a777bd1fe51724c9e34f46c83555bbc1b2502/NousResearch/hermes-agent)

---

Running an AI customer support agent in production means keeping a persistent service alive 24/7
with conversation memory that survives restarts, concurrent session handling for multiple customers,
secure API credential management, and webhook endpoints for helpdesk integrations. Without a
managed host, you're managing Docker, inter-service networking, SSL, and database backups manually.

Railway handles all of it. Hermes runs as an always-on support agent with persistent PostgreSQL
memory — customer context and ticket history survive every redeploy.

Typical cost: **~$5–10/month** on Railway's Hobby plan for the full stack. Compare that to
Intercom at $74/seat/month, Zendesk Suite at $55/seat/month, or Freshdesk Growth at $18/seat/month
— all of which cap AI features behind higher tiers. Hermes gives you unlimited AI-handled
conversations at a flat infrastructure cost.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Hermes Agent | [sahilrupani/hermes-agent-on-railway](https://github.com/sahilrupani/hermes-agent-on-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 9119 | Port the Hermes web dashboard listens on; the public domain routes here. Keep it at 9119. |
| `ADMIN_PASSWORD` | (secret) | Password for the Hermes dashboard. Use a long random value, since the dashboard can hold API keys. |
| `ADMIN_USERNAME` | (secret) | Username you choose for signing in to the Hermes dashboard. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/data`

**Category:** AI/ML · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/hermes-support-engine)
