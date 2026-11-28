# Deploy DB-GPT Data Agent + Auth Gateway on Railway

DB-GPT data agent: chat with SQL and docs, private behind a login gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/db-gpt-data-agent-auth-gateway)

## About

DB-GPT is an open source AI native data app framework. Ask questions about your databases in plain language and get SQL, charts and answers back, analyze Excel and CSV files, build knowledge bases for RAG, generate dashboards, and run multi agent data analysis and AWEL workflows. This template runs it against any OpenAI compatible API, with no GPU needed.

DB-GPT has no built in login: every visitor is treated as an admin, and the app can run SQL against connected databases and execute agent generated code. This template therefore never exposes it directly. The DB-GPT service runs on Railway's private network only, and a small Caddy gateway is the single public entry point, protected by a generated username and password and a cross site request guard. DB-GPT uses the official no GPU image `eosphorosai/dbgpt-openai:v0.8.2`, stores its metadata in SQLite and its vectors in embedded Chroma, both on one persistent volume, and keeps its database migrations on that same volume so redeploys and upgrades are safe.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DB-GPT Gateway | `caddy:2.11-alpine` | Web service |
| DB-GPT | `eosphorosai/dbgpt-openai:v0.8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | DB-GPT Gateway | 8080 | Port the gateway listens on. Railway's healthcheck and the public domain both target it. |
| `UPSTREAM` | DB-GPT Gateway | - | Private address of the DB-GPT service (host and port). DB-GPT has no public domain; all traffic goes through this gateway. |
| `UI_PASSWORD` | DB-GPT Gateway | (secret) | Password for the DB-GPT login prompt. Generated on deploy; change it here at any time and the gateway restarts with the new value. |
| `UI_USERNAME` | DB-GPT Gateway | (secret) | Username for the DB-GPT login prompt. DB-GPT itself has no login, so this gateway is the only thing between the internet and an app that runs SQL and code. |
| `PORT` | DB-GPT | 5670 | Webserver listen port. The start command writes it into the generated config, and Railway's healthcheck probes $PORT, so keep it equal to the port the gateway's UPSTREAM points at. |
| `DBGPT_LANG` | DB-GPT | en | UI and prompt language: en, zh, fr, ja, ko or ru. |
| `LLM_MODEL_NAME` | DB-GPT | gpt-4o | Chat model name sent to the provider (upstream default). Must be a model your key can use. |
| `OPENAI_API_KEY` | DB-GPT | (secret) | Required. API key for the chat model and the embedding model. Any OpenAI compatible provider works: set OPENAI_API_BASE, EMBEDDING_MODEL_API_URL and the model names to match it. The service refuses to start without it. |
| `DBGPT_LOG_LEVEL` | DB-GPT | INFO | Log level: DEBUG, INFO, WARNING, ERROR or CRITICAL. |
| `OPENAI_API_BASE` | DB-GPT | https://api.openai.com/v1 | Base URL of the OpenAI compatible chat API. Change it for OpenRouter, DeepSeek, Azure style gateways, a LiteLLM proxy or any other compatible endpoint. |
| `DBGPT_ENCRYPT_KEY` | DB-GPT | - | Encrypts secrets stored by AWEL flows and data source configs. Generated once; changing it later makes stored encrypted values unreadable. |
| `LLM_MODEL_PROVIDER` | DB-GPT | proxy/openai | DB-GPT model provider. proxy/openai covers every OpenAI compatible API; other values include proxy/deepseek, proxy/anthropic, proxy/ollama, proxy/tongyi and proxy/zhipuai (all bundled in this image). |
| `EMBEDDING_MODEL_NAME` | DB-GPT | text-embedding-3-small | Embedding model used for knowledge bases and schema retrieval. |
| `EMBEDDING_MODEL_API_URL` | DB-GPT | https://api.openai.com/v1/embeddings | Full embeddings endpoint URL (not just the base). Uses OPENAI_API_KEY. |
| `EMBEDDING_MODEL_PROVIDER` | DB-GPT | proxy/openai | Embedding provider. proxy/openai covers any OpenAI compatible embeddings API. |
| `DBGPT_CORS_ALLOWED_ORIGINS` | DB-GPT | - | Allowed CORS origins (comma separated). Locked to the gateway's public URL instead of the upstream wildcard. Add your custom domain here if you attach one. |

## Configuration

- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VUlfVVNFUk5BTUU6P1VJX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtVSV9QQVNTV09SRDo/VUlfUEFTU1dPUkQgaXMgcmVxdWlyZWR9Igo6ICIke1VQU1RSRUFNOj9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCkhBU0g9IiQoY2FkZHkgaGFzaC1wYXNzd29yZCAtLXBsYWludGV4dCAiJFVJX1BBU1NXT1JEIikiCnByaW50ZiAnJXNcbicgXAogICd7JyBcCiAgJyAgYXV0b19odHRwcyBvZmYnIFwKICAnICBhZG1pbiBvZmYnIFwKICAnICBzZXJ2ZXJzIHsnIFwKICAnICAgIHByb3RvY29scyBoMSBoMmMnIFwKICAnICB9JyBcCiAgJ30nIFwKICAiOiRQT1JUIHsiIFwKICAnICBAY3Jvc3NzaXRlIHsnIFwKICAnICAgIGhlYWRlciBTZWMtRmV0Y2gtU2l0ZSBjcm9zcy1zaXRlJyBcCiAgJyAgICBub3QgeycgXAogICcgICAgICBtZXRob2QgR0VUIEhFQUQnIFwKICAnICAgICAgaGVhZGVyIFNlYy1GZXRjaC1Nb2RlIG5hdmlnYXRlJyBcCiAgJyAgICB9JyBcCiAgJyAgfScgXAogICcgIGhhbmRsZSAvZ2F0ZXdheS1oZWFsdGggeycgXAogICcgICAgcmVzcG9uZCAib2siIDIwMCcgXAogICcgIH0nIFwKICAnICBoYW5kbGUgeycgXAogICcgICAgcmVzcG9uZCBAY3Jvc3NzaXRlICJjcm9zcy1zaXRlIHJlcXVlc3QgYmxvY2tlZCIgNDAzJyBcCiAgJyAgICBiYXNpY19hdXRoIHsnIFwKICAiICAgICAgJFVJX1VTRVJOQU1FICRIQVNIIiBcCiAgJyAgICB9JyBcCiAgIiAgICByZXZlcnNlX3Byb3h5ICRVUFNUUkVBTSIgXAogICcgIH0nIFwKICAnfScgPiAvZXRjL2NhZGR5L0NhZGR5ZmlsZQpleGVjIGNhZGR5IHJ1biAtLWNvbmZpZyAvZXRjL2NhZGR5L0NhZGR5ZmlsZSAtLWFkYXB0ZXIgY2FkZHlmaWxlCg== | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7T1BFTkFJX0FQSV9LRVk6P09QRU5BSV9BUElfS0VZIGlzIHJlcXVpcmVkIChhbnkgT3BlbkFJIGNvbXBhdGlibGUga2V5LCBzZWUgT1BFTkFJX0FQSV9CQVNFKX0iCjogIiR7REJHUFRfRU5DUllQVF9LRVk6P0RCR1BUX0VOQ1JZUFRfS0VZIGlzIHJlcXVpcmVkfSIKY2FzZSAiJFBPUlQiIGluICcnfCpbITAtOV0qKSBlY2hvICJQT1JUIG11c3QgYmUgYSBudW1iZXIsIGdvdDogJFBPUlQiID4mMjsgZXhpdCAxOzsgZXNhYwpEQVRBPS9hcHAvcGlsb3QvZGF0YQpta2RpciAtcCAiJERBVEEvbWV0YV9kYXRhIgojIEFsZW1iaWMgc2NhZmZvbGRpbmcgY29tZXMgZnJvbSB0aGUgaW1hZ2Ugb24gZXZlcnkgYm9vdC4gVGhlIGF1dG9nZW5lcmF0ZWQgcmV2aXNpb25zIGluCiMgbWV0YV9kYXRhL2FsZW1iaWMvdmVyc2lvbnMgYW5kIGRiZ3B0LmRiIGxpdmUgb24gdGhlIHZvbHVtZSwgc28gdGhleSBhbHdheXMgc3RheSBpbiBzeW5jLgpjcCAvYXBwL3BpbG90L21ldGFfZGF0YS9hbGVtYmljLmluaSAiJERBVEEvbWV0YV9kYXRhL2FsZW1iaWMuaW5pIgpjcCAtciAvYXBwL3BpbG90L21ldGFfZGF0YS9hbGVtYmljICIkREFUQS9tZXRhX2RhdGEvIgpjYXQgPiAvYXBwL2NvbmZpZ3MvZGJncHQtcmFpbHdheS50b21sIDw8J0VPRicKW3N5c3RlbV0KbGFuZ3VhZ2UgPSAiJHtlbnY6REJHUFRfTEFORzotZW59Igpsb2dfbGV2ZWwgPSAiJHtlbnY6REJHUFRfTE9HX0xFVkVMOi1JTkZPfSIKYXBpX2tleXMgPSBbXQplbmNyeXB0X2tleSA9ICIke2VudjpEQkdQVF9FTkNSWVBUX0tFWX0iCgpbc2VydmljZS53ZWJdCmhvc3QgPSAiMC4wLjAuMCIKcG9ydCA9IF9fUE9SVF9fCmNvcnNfYWxsb3dlZF9vcmlnaW5zID0gIiR7ZW52OkRCR1BUX0NPUlNfQUxMT1dFRF9PUklHSU5TOi0qfSIKCltzZXJ2aWNlLndlYi5kYXRhYmFzZV0KdHlwZSA9ICJzcWxpdGUiCnBhdGggPSAiL2FwcC9waWxvdC9kYXRhL21ldGFfZGF0YS9kYmdwdC5kYiIKCltyYWcuc3RvcmFnZV0KW3JhZy5zdG9yYWdlLnZlY3Rvcl0KdHlwZSA9ICJjaHJvbWEiCnBlcnNpc3RfcGF0aCA9ICJwaWxvdC9kYXRhIgoKW21vZGVsc10KW1ttb2RlbHMubGxtc11dCm5hbWUgPSAiJHtlbnY6TExNX01PREVMX05BTUU6LWdwdC00b30iCnByb3ZpZGVyID0gIiR7ZW52OkxMTV9NT0RFTF9QUk9WSURFUjotcHJveHkvb3BlbmFpfSIKYXBpX2Jhc2UgPSAiJHtlbnY6T1BFTkFJX0FQSV9CQVNFOi1odHRwczovL2FwaS5vcGVuYWkuY29tL3YxfSIKYXBpX2tleSA9ICIke2VudjpPUEVOQUlfQVBJX0tFWX0iCgpbW21vZGVscy5lbWJlZGRpbmdzXV0KbmFtZSA9ICIke2VudjpFTUJFRERJTkdfTU9ERUxfTkFNRTotdGV4dC1lbWJlZGRpbmctMy1zbWFsbH0iCnByb3ZpZGVyID0gIiR7ZW52OkVNQkVERElOR19NT0RFTF9QUk9WSURFUjotcHJveHkvb3BlbmFpfSIKYXBpX3VybCA9ICIke2VudjpFTUJFRERJTkdfTU9ERUxfQVBJX1VSTDotaHR0cHM6Ly9hcGkub3BlbmFpLmNvbS92MS9lbWJlZGRpbmdzfSIKYXBpX2tleSA9ICIke2VudjpPUEVOQUlfQVBJX0tFWX0iCkVPRgpzZWQgLWkgInMvX19QT1JUX18vJFBPUlQvIiAvYXBwL2NvbmZpZ3MvZGJncHQtcmFpbHdheS50b21sCmV4ZWMgZGJncHQgc3RhcnQgd2Vic2VydmVyIC0tY29uZmlnIC9hcHAvY29uZmlncy9kYmdwdC1yYWlsd2F5LnRvbWwK | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/api/v1/chat/dialogue/health`
- **Volume:** `/app/pilot/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/db-gpt-data-agent-auth-gateway)
