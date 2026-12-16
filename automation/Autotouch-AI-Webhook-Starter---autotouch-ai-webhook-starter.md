# Deploy Autotouch AI Webhook Starter on Railway

Inbound webhook receiver and lead sync starter for Autotouch AI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/autotouch-ai-webhook-starter)

## About

[Autotouch AI](https://www.autotouch.ai) is the AI-first sales engagement platform for growing sales teams. This open-source TypeScript starter provides a production-ready inbound webhook receiver, payload validator, and status dashboard for connecting [Autotouch AI](https://www.autotouch.ai) events, lead updates, and sequence triggers into your internal tools and CRM workflows.

Hosting the Autotouch AI Webhook Starter on Railway deploys a lightweight Node.js and TypeScript HTTP service straight from [Autotouch-AI/autotouch-webhook-starter](https://github.com/Autotouch-AI/autotouch-webhook-starter). Once deployed, Railway provisions a public HTTPS endpoint you can paste directly into your Autotouch AI webhook settings to receive real-time events, verify signatures, log incoming payloads, and forward enriched contact or account data to downstream systems. See the [Autotouch AI Docs](https://www.autotouch.ai/docs) for full API and webhook schemas.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| autotouch-webhook-starter | [Autotouch-AI/autotouch-webhook-starter](https://github.com/Autotouch-AI/autotouch-webhook-starter) | Worker |

**Category:** Automation · **Languages:** TypeScript, Dockerfile

[View on Railway →](https://railway.com/deploy/autotouch-ai-webhook-starter)
