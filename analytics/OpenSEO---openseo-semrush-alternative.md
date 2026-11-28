# Deploy OpenSEO on Railway

Keyword research, rank tracking, backlinks and site audits you host.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openseo-semrush-alternative)

## About

![OpenSEO logo](https://raw.githubusercontent.com/every-app/open-seo/main/public/android-chrome-512x512.png)

OpenSEO is an open source **SEO platform** for keyword research, rank tracking, competitor insights, backlinks, site audits and AI visibility tracking, built as a lighter alternative to Semrush and Ahrefs. Instead of a monthly seat, it runs on your own DataForSEO API key, so you pay the data provider only for the lookups you make. It's MIT-licensed, has about 27,700 GitHub stars, and ships an MCP server so AI agents such as Claude Code, Codex, ChatGPT and Cursor can pull SEO data and run audits for you. This template deploys OpenSEO on Railway as two services: the app, with its database and files on a volume, and a Caddy gateway that holds the only public domain and protects everything with a username and password. The site auditor works straight away; keyword, backlink and rank data switch on when you add your DataForSEO key. Hosting costs about $5–10/month on Railway, plus DataForSEO usage.

---

Big SEO suites bundle dozens of tools behind one subscription and charge per seat. Many founders and small teams only need a handful of workflows: find keywords, track a few rankings, check backlinks, fix site issues. OpenSEO focuses on those, and you pay for data as you use it.

**Why a gateway.** OpenSEO's Docker self-host mode used here has no login of its own; it runs as a single built-in admin, and upstream advises putting it behind an authenticating proxy. The gateway is that proxy. Every request is checked against `GATEWAY_USERNAME` and `GATEWAY_PASSWORD` before it reaches the app over Railway's private network, and the app itself has no public URL.

**Fast boots.** Upstream's container normally compiles its front end on every start. This template does that once at image build time, so each deploy starts serving in seconds instead of rebuilding inside the health-check window.

**Bring your own data key.** Keyword volumes, SERPs, backlinks, domain overviews and rank checks come from DataForSEO. Set `DATAFORSEO_API_KEY` to the base64 of your DataForSEO login and API password. Until then, those features show as unavailable and `/api/health` tells you what's missing.

**Shared login.** Behind the gateway everyone uses the same username and password, so treat it as a team password. Change `GATEWAY_PASSWORD` and redeploy to rotate it when someone leaves.

**AI agents.** The AI and MCP page shows the MCP server URL for your agent, and the optional in-app assistant, SAM, runs on any OpenRouter model when you add `OPENROUTER_API_KEY`.

Typical cost: **~$5–10/month** on Railway for both services, plus DataForSEO's pay-as-you-go charges. Semrush and Ahrefs entry plans cost roughly $130–140 a month per user. OpenSEO's own hosted version is $10/month and adds a markup on data requests; self-hosting avoids that markup.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gateway | [gridalpha/openseo-railway](https://github.com/gridalpha/openseo-railway) | Web service |
| open-seo | [gridalpha/openseo-railway](https://github.com/gridalpha/openseo-railway) | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | gateway | 8080 | Public HTTP port for the proxy |
| `GATEWAY_PASSWORD` | gateway | (secret) | Password you sign in with. This is the deployment's only credential. |
| `GATEWAY_USERNAME` | gateway | (secret) | Username you sign in with |
| `OPENSEO_UPSTREAM` | gateway | - | Private address of the OpenSEO app service |
| `PORT` | open-seo | 3001 | HTTP port the app serves on |
| `ALLOWED_HOST` | open-seo | .railway.app | Host allow-list; a leading dot covers subdomains. Set your own domain in the same form if you attach one. |
| `DATAFORSEO_API_KEY` | open-seo | (secret) | base64 of your DataForSEO login:password. Keyword, backlink, domain and rank data stay unavailable until it is set; site audits work without it. |
| `OPENROUTER_API_KEY` | open-seo | (secret) | Set this only if you want SAM, the in-app SEO agent. |

## Configuration

- **Healthcheck:** `/healthz`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/api/health`
- **Volume:** `/data`

**Category:** Analytics · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/openseo-semrush-alternative)
