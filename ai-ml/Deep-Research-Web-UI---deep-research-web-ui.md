# Deploy Deep Research Web UI on Railway

AI deep-research agent that writes cited reports from live web search

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deep-research-web-ui)

## About

[Deep Research Web UI](https://github.com/AnotiaWang/deep-research-web-ui) is an open-source AI deep-research agent that turns any question into a **cited report**: it plans searches, browses the web, verifies findings against real source pages, visualizes the research tree, and lets you inspect and follow up on every citation. Export reports to Markdown or PDF.

This template runs the official `anotia/deep-research-web` image (Nuxt/Nitro server) as a single stateless service with a public HTTPS domain and healthcheck. No database is required — research history is stored in each visitor's browser.

By default the app runs in **Client Mode**: every visitor enters their own AI and web-search API keys in the browser settings, so the public instance never exposes your keys. Supported providers include OpenAI, OpenAI-compatible endpoints (OpenRouter, DeepSeek, Ollama, LM Studio…), Gemini, Anthropic and more, with Tavily, Firecrawl, Google PSE or SearXNG for web search.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Deep Research Web | `anotia/deep-research-web:latest` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deep-research-web-ui)
