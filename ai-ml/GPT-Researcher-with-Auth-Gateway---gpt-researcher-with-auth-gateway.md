# Deploy GPT Researcher with Auth Gateway on Railway

GPT Researcher deep research agent and UI behind a password gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gpt-researcher-with-auth-gateway)

## About

GPT Researcher is an open source deep research agent. Give it a question and it plans the sub queries, searches the web, reads and filters the sources, and writes a long, cited report that you can export as Markdown, PDF or Word. It can also research your own uploaded documents and chat with you about a finished report.

Hosting GPT Researcher means running two containers: the FastAPI backend, which runs the research and streams progress over a websocket, and the Next.js web UI. The app has no login of its own and it fetches arbitrary URLs, so it must never face the internet directly. This template keeps both services private and puts a small Caddy gateway in front as the only public service. The gateway asks for a username and a generated password, then routes the API, websocket and report file paths to the backend and everything else to the UI on a single origin. Official release images are pinned to `3.8.0`, and a volume on the backend keeps your research history, generated reports and uploaded documents across redeploys.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| gpt-researcher | `ghcr.io/assafelovic/gpt-researcher:3.8.0` | Database |
| gpt-researcher-gateway | `caddy:2.11-alpine` | Web service |
| gpt-researcher-ui | `ghcr.io/assafelovic/gpt-researcher-frontend-nextjs:3.8.0` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | gpt-researcher | 8000 | FastAPI listen port. The start command passes it to uvicorn and Railway probes $PORT for the healthcheck. The gateway's BACKEND_UPSTREAM points at 8000, so keep both in step. |
| `DOC_PATH` | gpt-researcher | /data/my-docs | Folder for documents you upload in the UI for local and hybrid research. On the volume so uploads survive redeploys. |
| `FAST_LLM` | gpt-researcher | - | Optional. provider:model for quick steps such as summaries, for example openai:gpt-4o-mini or anthropic:claude-haiku-4-5. Leave empty for the upstream default. |
| `EMBEDDING` | gpt-researcher | - | Optional. provider:model for embeddings, default openai:text-embedding-3-small. |
| `RETRIEVER` | gpt-researcher | - | Optional. Comma separated web retrievers, default tavily. Others include duckduckgo, searx, brave, serper, google, bing, arxiv. Each one needs its own key variable except duckduckgo and arxiv. |
| `SMART_LLM` | gpt-researcher | - | Optional. provider:model that writes the report. Leave empty for the upstream default. |
| `STRATEGIC_LLM` | gpt-researcher | - | Optional. provider:model used for planning. Leave empty for the upstream default. |
| `OPENAI_API_KEY` | gpt-researcher | (secret) | OpenAI API key. The default models (FAST_LLM, SMART_LLM, STRATEGIC_LLM) and embeddings all use OpenAI, so research fails until this is set or you point those variables at another provider. The service boots without it. |
| `TAVILY_API_KEY` | gpt-researcher | (secret) | Tavily search API key for the default web retriever. Research fails until this is set or RETRIEVER names another search engine (for example duckduckgo, which needs no key). The service boots without it. |
| `OPENAI_BASE_URL` | gpt-researcher | - | Optional. Base URL of an OpenAI compatible endpoint (LiteLLM, OpenRouter, a private Ollama service) used instead of api.openai.com. |
| `ANTHROPIC_API_KEY` | gpt-researcher | (secret) | Optional. Needed only when one of the LLM variables uses the anthropic provider. |
| `LANGCHAIN_API_KEY` | gpt-researcher | (secret) | Optional. LangSmith key for tracing research runs. |
| `REPORT_STORE_PATH` | gpt-researcher | /data/reports.json | Where the research history (reports and their chat threads) is stored. On the volume so it survives redeploys. |
| `PORT` | gpt-researcher-gateway | 8080 | Port the gateway listens on. Railway probes it for the healthcheck and the public domain targets it. |
| `UI_PASSWORD` | gpt-researcher-gateway | (secret) | Password for the browser login prompt. Generated on deploy. Change it here at any time and redeploy the gateway. |
| `UI_USERNAME` | gpt-researcher-gateway | (secret) | Username for the browser login prompt in front of GPT Researcher. No spaces. |
| `SESSION_TOKEN` | gpt-researcher-gateway | (secret) | Value of the session cookie the gateway sets after a successful login, so websocket connections work in browsers that do not resend the login on them. Rotate it to sign every browser out. |
| `BACKEND_UPSTREAM` | gpt-researcher-gateway | - | Private address of the GPT Researcher API. Receives /ws, /api, /outputs, /report, /files and /upload. |
| `FRONTEND_UPSTREAM` | gpt-researcher-gateway | - | Private address of the Next.js UI. Receives every other path. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | gpt-researcher-gateway | true | The Caddy image is Alpine based. This lets it resolve the private addresses of the two services behind it. |
| `PORT` | gpt-researcher-ui | 3000 | Next.js listen port. The start command binds 3000 on every interface and Railway probes $PORT for the healthcheck. The gateway's FRONTEND_UPSTREAM points at 3000. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | gpt-researcher-ui | true | The image is Alpine based. This lets it resolve and serve Railway private network addresses. |

## Configuration

- **Start command:** `sh -c 'mkdir -p /data/outputs /data/my-docs && rm -rf /usr/src/app/outputs && ln -s /data/outputs /usr/src/app/outputs && exec uvicorn main:app --host 0.0.0.0 --port "$PORT" --workers 1'`
- **Healthcheck:** `/`
- **Volume:** `/data`
- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7VUlfVVNFUk5BTUU6P1VJX1VTRVJOQU1FIGlzIHJlcXVpcmVkfSIKOiAiJHtVSV9QQVNTV09SRDo/VUlfUEFTU1dPUkQgaXMgcmVxdWlyZWR9Igo6ICIke1NFU1NJT05fVE9LRU46P1NFU1NJT05fVE9LRU4gaXMgcmVxdWlyZWR9Igo6ICIke0JBQ0tFTkRfVVBTVFJFQU06P0JBQ0tFTkRfVVBTVFJFQU0gaXMgcmVxdWlyZWR9Igo6ICIke0ZST05URU5EX1VQU1RSRUFNOj9GUk9OVEVORF9VUFNUUkVBTSBpcyByZXF1aXJlZH0iCkhBU0g9IiQoY2FkZHkgaGFzaC1wYXNzd29yZCAtLXBsYWludGV4dCAiJFVJX1BBU1NXT1JEIikiCmNhdCA+IC9ldGMvY2FkZHkvQ2FkZHlmaWxlIDw8Q0FERFkKewogIGF1dG9faHR0cHMgb2ZmCiAgYWRtaW4gb2ZmCiAgc2VydmVycyB7CiAgICBwcm90b2NvbHMgaDEgaDJjCiAgfQp9CjokUE9SVCB7CiAgQGhlYWx0aCBwYXRoIC9nYXRld2F5LWhlYWx0aAogIEBub3Nlc3Npb24gbm90IGhlYWRlcl9yZWdleHAgQ29va2llICIoXnw7ID8pZ3B0cl9nYXRlPSRTRVNTSU9OX1RPS0VOKDt8XCQpIgogIEBiYWNrZW5kIHBhdGggL3dzIC9vdXRwdXRzLyogL2FwaS8qIC9yZXBvcnQvKiAvZmlsZXMvKiAvdXBsb2FkLyoKICByb3V0ZSB7CiAgICByZXNwb25kIEBoZWFsdGggIm9rIiAyMDAKICAgIGJhc2ljX2F1dGggQG5vc2Vzc2lvbiB7CiAgICAgICRVSV9VU0VSTkFNRSAkSEFTSAogICAgfQogICAgaGVhZGVyIEBub3Nlc3Npb24gK1NldC1Db29raWUgImdwdHJfZ2F0ZT0kU0VTU0lPTl9UT0tFTjsgUGF0aD0vOyBIdHRwT25seTsgU2VjdXJlOyBTYW1lU2l0ZT1MYXg7IE1heC1BZ2U9MjU5MjAwMCIKICAgIHJldmVyc2VfcHJveHkgQGJhY2tlbmQgJEJBQ0tFTkRfVVBTVFJFQU0gewogICAgICBoZWFkZXJfdXAgLUF1dGhvcml6YXRpb24KICAgIH0KICAgIHJldmVyc2VfcHJveHkgJEZST05URU5EX1VQU1RSRUFNIHsKICAgICAgaGVhZGVyX3VwIC1BdXRob3JpemF0aW9uCiAgICB9CiAgfQp9CkNBRERZCmV4ZWMgY2FkZHkgcnVuIC0tY29uZmlnIC9ldGMvY2FkZHkvQ2FkZHlmaWxlIC0tYWRhcHRlciBjYWRkeWZpbGUK | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'echo IyBncHQtcmVzZWFyY2hlci11aSBzdGFydCBzY3JpcHQuIFNoaXBwZWQgYmFzZTY0IGVuY29kZWQgaW4gdGhlIHNlcnZpY2Ugc3RhcnRDb21tYW5kLgojIFRoZSAzLjguMCBmcm9udGVuZCBpbWFnZSBwcnVuZXMgZGV2RGVwZW5kZW5jaWVzLCBidXQgbmV4dC5jb25maWcubWpzIHN0aWxsIGltcG9ydHMKIyAiQGR1Y2FuaDI5MTIvbmV4dC1wd2EiIChhIGRldkRlcGVuZGVuY3kpLCBzbyBgbmV4dCBzdGFydGAgZGllcyB3aXRoIEVSUl9NT0RVTEVfTk9UX0ZPVU5ELgojIFRoZSBQV0Egd3JhcHBlciBvbmx5IG1hdHRlcnMgYXQgYnVpbGQgdGltZTsgc3R1YiBpdCB3aXRoIGEgcGFzcy10aHJvdWdoIHNvIHRoZSB1bmNoYW5nZWQKIyB1cHN0cmVhbSBjb25maWcgbG9hZHMuIFJlbW92ZSB0aGlzIG9uY2UgdXBzdHJlYW0gc2hpcHMgYSBmaXhlZCBpbWFnZS4Kc2V0IC1lCmQ9L2FwcC9ub2RlX21vZHVsZXMvQGR1Y2FuaDI5MTIvbmV4dC1wd2EKaWYgWyAhIC1mICIkZC9wYWNrYWdlLmpzb24iIF07IHRoZW4KICBta2RpciAtcCAiJGQiCiAgcHJpbnRmICclc1xuJyAneyJuYW1lIjoiQGR1Y2FuaDI5MTIvbmV4dC1wd2EiLCJ2ZXJzaW9uIjoiMC4wLjAtcmFpbHdheS1zdHViIiwidHlwZSI6Im1vZHVsZSIsIm1haW4iOiJpbmRleC5qcyIsImV4cG9ydHMiOiIuL2luZGV4LmpzIn0nID4gIiRkL3BhY2thZ2UuanNvbiIKICBwcmludGYgJyVzXG4nICdleHBvcnQgZGVmYXVsdCAoKSA9PiAoY29uZmlnKSA9PiBjb25maWc7JyA+ICIkZC9pbmRleC5qcyIKICBlY2hvICJbcmFpbHdheV0gc3R1YmJlZCBtaXNzaW5nIEBkdWNhbmgyOTEyL25leHQtcHdhIgpmaQpleGVjIC9hcHAvbm9kZV9tb2R1bGVzLy5iaW4vbmV4dCBzdGFydCAtSCA6OiAtcCAzMDAwCg== | base64 -d | sh'`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/gpt-researcher-with-auth-gateway)
