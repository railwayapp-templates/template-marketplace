# Deploy Farglass on Railway

Private web search and page-to-Markdown reader for AI agents, REST and MCP

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/farglass)

## About

Farglass gives AI agents and apps web search and page reading on a server you own. It runs a private [SearXNG](https://github.com/searxng/searxng) metasearch instance next to a small Node.js API that returns search results as clean JSON, turns any public web page into Markdown with its title, author, date and canonical URL, and offers both as an MCP endpoint for Cursor, VS Code and any other MCP client. One API key, generated when you deploy. Open source under the MIT licence: [github.com/socialscrapers/farglass](https://github.com/socialscrapers/farglass).

The template deploys two services:

- **Farglass** (Node.js 22, public domain): `GET /search`, `GET /read` and `POST /mcp`, protected by an API key that Railway generates at deploy time.
- **SearXNG** (official image, no public domain): queries Bing, Yahoo, Brave, Wikipedia, news sites, GitHub, Stack Overflow, arXiv and more at once. Only Farglass reaches it, over Railway's private network.

No browser, database, volume or third-party API keys, and nothing to fill in. Both services are up in about a minute.

**After the deploy:** open the **Farglass** service. **Settings → Networking** shows your URL, **Variables → API_KEY** is your key, and **Variables → MCP_URL** is the address for MCP clients.

**Safe by default:**

- Every endpoint except `/health` needs the key; each key gets 60 requests a minute.
- The reader resolves every host itself and refuses private, loopback, link-local, carrier-grade NAT, cloud metadata and IPv6 private addresses and `*.railway.internal`, then connects to exactly the address it checked, so DNS rebinding cannot reach your private network. Every redirect is checked again, at most 5.
- Pages are capped at 5 MB (compressed and decompressed), each read has a 15-second deadline, and at most 4 pages are fetched at once.
- Only HTML, XHTML and plain text are read. robots.txt is respected by default, and requests carry an honest user agent that links to the project.

**Cost:** measured on Railway after 15 minutes idle, both services together use about 300 MB of memory (falling to 275 MB) and under 0.01 vCPU. That is about $3 a month at Railway's prices ($10 per GB of memory and $20 per vCPU a month). Searching and reading add a little CPU while they run. On the Hobby plan, whose $5 a month includes $5 of usage, Farglass on its own should stay within the included usage under light use.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Farglass | [socialscrapers/farglass](https://github.com/socialscrapers/farglass) (root: /reader) | Web service |
| SearXNG | [socialscrapers/farglass](https://github.com/socialscrapers/farglass) (root: /searxng) | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | Farglass | 8080 | Port the reader listens on and Railway routes to. |
| `API_KEY` | Farglass | (secret) | Your API key (generated). Send it as "Authorization: Bearer <key>" to /search, /read and /mcp. |
| `MCP_URL` | Farglass | - | Your MCP endpoint (Streamable HTTP). Add it to your MCP client with the API key as a bearer token. |
| `SEARXNG_URL` | Farglass | - | SearXNG over the private network. It has no public address. |
| `PORT` | SearXNG | 8080 | Port SearXNG listens on, used by the healthcheck. |
| `SEARXNG_SECRET` | SearXNG | (secret) | SearXNG's own secret key (generated). |
| `SEARXNG_CONTACT_URL` | SearXNG | https://github.com/socialscrapers/farglass | Wikipedia asks every client to name a contact. Set your own site or a mailto: address. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/healthz`

**Category:** AI/ML · **Languages:** JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/farglass)
