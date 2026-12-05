# Deploy Zi Wei Dou Shu 紫微斗数 | Purple Star Astrology with AI Readings on Railway

Zi Wei Dou Shu (紫微斗数) charts, classics and AI readings

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/ziwei-doushu)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/ziwei-doushu?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=ziwei-doushu)

Your own [Zi Wei Dou Shu](https://github.com/Renhuai123/ziwei-doushu) (紫微斗数, Purple Star Astrology) site: enter a birth date and time and get a full twelve-palace chart, with AI readings in the Ni Haixia (倪海厦《天纪》) tradition from the model of your choice. It's built on the open-source charting engine [Renhuai123/ziwei-doushu](https://github.com/Renhuai123/ziwei-doushu) (MIT, 12k+ stars). The interface is in Chinese.

One small service, with no database and no volume. Charts are computed in the visitor's browser by the open-source engine. It handles true solar time by birthplace longitude, China's 1986–1991 daylight saving, leap months and the late Zi hour (晚子时), as well as the Four Transformations (四化) for the natal chart, the decade (大限) and the year (流年), and 1,100+ pattern rules. The service serves the pages and, when you add a key, the AI readings.

- **Chart (排盘)**: twelve palaces with star brightness, transformations and self-transformations, and switching between the natal chart, the decade and the year.
- **AI readings (命理解读)**: the reading panel and follow-up chat for life themes, relationships, career, wealth and health.
- **Compatibility (合盘)**: two charts read together.
- **Classics library (古籍原典库)**: 《骨髓赋》, 《紫微斗数全集》 and 《紫微斗数全书》, with full-text search.
- **Star encyclopedia (命理百科)**: the 14 major stars in each of the 12 palaces.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| ziwei-doushu | `ghcr.io/two-workspaces/ziwei-doushu:af234f3` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the site listens on. Leave as is. |
| `AI_MODEL` | deepseek-flash | Model name at that API, e.g. gpt-5-mini on OpenAI or deepseek/deepseek-v4-flash on OpenRouter |
| `AI_API_KEY` | (secret) | Optional. An OpenAI-compatible API key (DeepSeek by default) turns on AI readings. Empty = charts only. |
| `AI_BASE_URL` | https://api.deepseek.com | OpenAI-compatible API base URL. OpenAI: https://api.openai.com/v1, OpenRouter: https://openrouter.ai/api/v1 |
| `AI_REQUESTS_PER_HOUR` | 30 | AI requests allowed per visitor IP per hour, so a public site can't drain your key. 0 = no limit |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/ziwei-doushu)
