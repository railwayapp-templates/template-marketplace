# Deploy CLIProxyAPI on Railway

Run CLIProxyAPI with a dashboard for usage, cost, quota and failures.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/cpa-manager-cliproxyapi)

## About

![CPA Manager Plus logo](https://github.com/seakee.png)

CLIProxyAPI is an open source **AI gateway** that turns your model accounts and API keys into one OpenAI, Gemini, Claude and Codex compatible endpoint, so any client or SDK can use them with a single key. CPA Manager Plus is a self-hosted **management panel and observability dashboard** for it: it keeps persistent request history and breaks down tokens, estimated cost, quota windows, failures and account health by model, provider, account and API key. Both projects are MIT licensed; CLIProxyAPI has about 59,200 GitHub stars and CPA Manager Plus about 4,100. This template deploys CLIProxyAPI 8.0.51 and CPA Manager Plus 1.14.10 in Full Mode, already connected over Railway's private network with generated keys, volumes and health checks. Hosted gateways and observability tools usually charge per request or per seat. This stack on Railway costs about $5–10/month, plus whatever you pay your model providers.

---

Running a gateway on a laptop means it stops when the laptop sleeps, and its usage data disappears with each restart. Hosting both services gives every app and teammate a stable endpoint and keeps the history in one place.

**One compatible endpoint.** Clients call OpenAI, Gemini, Claude or Codex style APIs at one URL with one client key, and CLIProxyAPI routes them to your configured providers.

**Many providers and accounts.** Configure Gemini, Codex, Claude, Vertex, xAI and OpenAI-compatible providers, with priorities, model aliases and several accounts per provider.

**Request monitoring.** Search persistent request history with status, latency, tokens and redacted failure evidence to find out why requests fail.

**Cost and usage analytics.** Break down calls, tokens and estimated cost by model, provider, account, API key, project and time range. Prices sync from public model price lists, with local overrides.

**Quota and account health.** See credential state, quota windows and reset times, so an exhausted account shows up before your users notice.

**Configuration in a panel.** Manage providers, OAuth logins, client keys, plugins and logs without editing files by hand.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| CLIProxyAPI | `ghcr.io/onepush-dev/cpa-cliproxyapi:8.0.51` | Web service |
| CPA Manager Plus | `ghcr.io/onepush-dev/cpa-manager-plus:1.14.10` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `CPA_API_KEY` | CLIProxyAPI | (secret) | Generated client API key for the proxy endpoints; seeds config.yaml on first boot |
| `MANAGEMENT_PASSWORD` | CLIProxyAPI | (secret) | Generated CPA management key; unlocks the management API and is shared with CPA Manager Plus |
| `CPA_UPSTREAM_URL` | CPA Manager Plus | - | Private URL of the CLIProxyAPI service that the panel manages and monitors |
| `CPA_MANAGEMENT_KEY` | CPA Manager Plus | - | CLIProxyAPI management key, referenced so the panel connects on first start |
| `CPA_MANAGER_ADMIN_KEY` | CPA Manager Plus | - | Generated admin key to sign in to the CPA Manager Plus panel |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Healthcheck:** `/health`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/cpa-manager-cliproxyapi)
