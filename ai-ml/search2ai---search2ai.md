# Deploy search2ai on Railway

Self-hosted search, news and crawl gateway for AI agents

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/search2ai)

## About

[search2ai](https://github.com/fatwang2/search2ai) is a self-hosted search gateway for AI agents. It exposes unified web search, news search and page extraction over a REST API and a remote MCP server, tries your configured providers (Search1API, Tavily, Serper, SerpAPI, Brave, Exa, SearXNG and more) in order with automatic fallback, and also offers drop-in compatible endpoints for Tavily, Exa, SearXNG, Search1API and Firecrawl clients.

This template runs:

- One stateless search2ai service built from the official repository Dockerfile (Node 22), listening on port 3014 behind a public Railway domain
- No database and no volume: all configuration comes from variables
- A generated gateway key in AUTH_KEYS (format sk- plus 48 hex characters)
- Bearer authentication enforced on /v1/search, /v1/news, /v1/crawl, /mcp and all /compat endpoints; only the info endpoints (/, /v1/health, /openapi.json) are public

**After deploy:**

1. Open the search2ai service, go to Variables and copy the value of AUTH_KEYS. Send it as `Authorization: Bearer` with every request.
2. Add at least one search provider key (for example SEARCH1API_KEY, TAVILY_KEY or SERPER_KEY) in Variables, or set SEARCH_SERVICE to keenable for keyless, IP rate-limited search. Without any provider, search requests return a 503 "no provider configured" error.
3. Check https://YOUR-RAILWAY-DOMAIN/v1/health to see which providers and fallback chains are active.
4. Test a search: POST https://YOUR-RAILWAY-DOMAIN/v1/search with JSON body {"query": "railway"} and the Bearer header.
5. Connect an MCP client (Claude, Cursor and others) to https://YOUR-RAILWAY-DOMAIN/mcp using the same Bearer header.
6. To give out more keys, append them to AUTH_KEYS separated by commas and redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| search2ai | [fatwang2/search2ai](https://github.com/fatwang2/search2ai) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3014 | Port the gateway listens on (matches the public domain target port). |
| `EXA_KEY` | - | Exa API key (search and crawl). |
| `JINA_KEY` | - | Jina Reader API key for page crawling. |
| `AUTH_KEYS` | (secret) | Comma-separated Bearer keys required on /v1/*, /mcp and /compat/*. Add more keys separated by commas. |
| `BRAVE_KEY` | - | Brave Search API key. |
| `SERPER_KEY` | - | Serper.dev API key (Google search and news). |
| `TAVILY_KEY` | - | Tavily API key (search and crawl). |
| `SERPAPI_KEY` | (secret) | SerpAPI key (Google search and news). |
| `NEWS_SERVICE` | - | Optional comma-separated news fallback chain, e.g. search1api,serper. |
| `CRAWL_SERVICE` | - | Optional comma-separated crawl fallback chain, e.g. search1api,jina. Keyless: keenable, jina, parallel. |
| `SEARCH1API_KEY` | (secret) | Search1API key (recommended; search, news and crawl). At least one provider is needed for results. |
| `SEARCH_SERVICE` | - | Optional comma-separated search fallback chain, e.g. search1api,tavily. Keyless options: keenable, parallel. |
| `SEARXNG_BASE_URL` | - | Base URL of a self-hosted SearXNG instance with JSON output enabled. |

## Configuration

- **Healthcheck:** `/v1/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/search2ai)
