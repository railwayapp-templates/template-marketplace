# Deploy bolt.diy AI App Builder + Auth Gateway on Railway

AI full stack app builder behind a password gateway, bring any LLM key

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/boltdiy-ai-app-builder-auth-gateway)

## About

bolt.diy is the open source version of Bolt.new: describe an app in plain language and an AI model writes it, installs its packages and runs it live in your browser, with a code editor, terminal and preview side by side. You choose the model: OpenAI, Anthropic, Gemini, OpenRouter, DeepSeek, Groq, xAI, Mistral, any OpenAI compatible endpoint, or your own Ollama server.

This template runs the official prebuilt image pinned to the current release, `ghcr.io/stackblitz-labs/bolt.diy:v1.0.3`, so nothing is compiled on Railway. bolt.diy has no login of its own and the server uses your provider keys for anyone who can reach it, so the app gets no public domain. A small Caddy gateway is the only way in: it asks for a username and a generated password, then proxies to bolt.diy over Railway's private network, streaming chat responses and keeping the cross origin isolation headers the in browser runtime needs.

The template also fixes the two things that break most bolt.diy deployments on Railway: Vite refusing unknown host names (which fails Railway's healthcheck and shows "Blocked request" on the public URL), and provider keys set as variables never reaching the app.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bolt-gateway | `caddy:2.11-alpine` | Web service |
| bolt-diy | `ghcr.io/stackblitz-labs/bolt.diy:v1.0.3` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | bolt-gateway | 8080 | Port the Caddy gateway listens on. |
| `UPSTREAM` | bolt-gateway | - | Private address of the bolt-diy service, including its port. |
| `BOLT_PASSWORD` | bolt-gateway | (secret) | Password for the bolt.diy login prompt. Generated on deploy; change it here at any time. |
| `BOLT_USERNAME` | bolt-gateway | (secret) | Username for the bolt.diy login prompt. |
| `PORT` | bolt-diy | 5173 | Port Railway's healthcheck probes. Must stay 5173: the start command (pnpm run start = vite preview --host :: --port 5173 --strictPort) hardcodes it. |
| `XAI_API_KEY` | bolt-diy | (secret) | Optional. Server side xAI key. |
| `GROQ_API_KEY` | bolt-diy | (secret) | Optional. Server side Groq key. |
| `OPENAI_API_KEY` | bolt-diy | (secret) | Optional. Server side OpenAI key used for every chat. You can instead paste keys per browser in the bolt.diy settings. |
| `MISTRAL_API_KEY` | bolt-diy | (secret) | Optional. Server side Mistral key. |
| `DEEPSEEK_API_KEY` | bolt-diy | (secret) | Optional. Server side DeepSeek key. |
| `ANTHROPIC_API_KEY` | bolt-diy | (secret) | Optional. Server side Anthropic key. |
| `OLLAMA_API_BASE_URL` | bolt-diy | - | Optional. Ollama base URL, for example http://ollama.railway.internal:11434. Include the port. |
| `OPENAI_LIKE_API_KEY` | bolt-diy | (secret) | Optional. Key for OPENAI_LIKE_API_BASE_URL. |
| `OPEN_ROUTER_API_KEY` | bolt-diy | (secret) | Optional. Server side OpenRouter key. |
| `OPENAI_LIKE_API_BASE_URL` | bolt-diy | - | Optional. Base URL of any OpenAI compatible endpoint (for example a LiteLLM gateway, http://litellm.railway.internal:4000/v1). |
| `GOOGLE_GENERATIVE_AI_API_KEY` | bolt-diy | (secret) | Optional. Server side Google Gemini key. |
| `CLOUDFLARE_INCLUDE_PROCESS_ENV` | bolt-diy | true | Makes the Cloudflare Vite preview server pass this service's variables into the bolt.diy worker. Without it the image ignores provider keys set here (it only reads .env/.dev.vars files, which the image does not contain). |
| `__VITE_ADDITIONAL_SERVER_ALLOWED_HOSTS` | bolt-diy | - | Host names Vite's preview server accepts (comma separated). Vite answers 403 'Blocked request. This host is not allowed' to any other Host header, including Railway's healthcheck. If you add a custom domain to bolt-gateway, append it here. |

## Configuration

- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7Qk9MVF9VU0VSTkFNRTo/Qk9MVF9VU0VSTkFNRSBpcyByZXF1aXJlZH0iCjogIiR7Qk9MVF9QQVNTV09SRDo/Qk9MVF9QQVNTV09SRCBpcyByZXF1aXJlZH0iCjogIiR7VVBTVFJFQU06P1VQU1RSRUFNIGlzIHJlcXVpcmVkfSIKSEFTSD0iJChjYWRkeSBoYXNoLXBhc3N3b3JkIC0tcGxhaW50ZXh0ICIkQk9MVF9QQVNTV09SRCIpIgpwcmludGYgJyVzXG4nIFwKICAneycgXAogICcgIGF1dG9faHR0cHMgb2ZmJyBcCiAgJyAgYWRtaW4gb2ZmJyBcCiAgJyAgc2VydmVycyB7JyBcCiAgJyAgICBwcm90b2NvbHMgaDEgaDJjJyBcCiAgJyAgfScgXAogICd9JyBcCiAgIjokUE9SVCB7IiBcCiAgJyAgaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7JyBcCiAgJyAgICByZXNwb25kICJvayIgMjAwJyBcCiAgJyAgfScgXAogICcgIEBjcm9zc3NpdGVfYXBpIHsnIFwKICAnICAgIHBhdGggL2FwaS8qJyBcCiAgJyAgICBoZWFkZXIgU2VjLUZldGNoLVNpdGUgY3Jvc3Mtc2l0ZScgXAogICcgIH0nIFwKICAnICBoYW5kbGUgeycgXAogICcgICAgYmFzaWNfYXV0aCB7JyBcCiAgIiAgICAgICRCT0xUX1VTRVJOQU1FICRIQVNIIiBcCiAgJyAgICB9JyBcCiAgJyAgICByZXNwb25kIEBjcm9zc3NpdGVfYXBpICJjcm9zcy1zaXRlIEFQSSByZXF1ZXN0IGJsb2NrZWQiIDQwMycgXAogICIgICAgcmV2ZXJzZV9wcm94eSAkVVBTVFJFQU0geyIgXAogICcgICAgICBmbHVzaF9pbnRlcnZhbCAtMScgXAogICcgICAgfScgXAogICcgIH0nIFwKICAnfScgPiAvZXRjL2NhZGR5L0NhZGR5ZmlsZQpleGVjIGNhZGR5IHJ1biAtLWNvbmZpZyAvZXRjL2NhZGR5L0NhZGR5ZmlsZSAtLWFkYXB0ZXIgY2FkZHlmaWxlCg== | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `pnpm run start`
- **Healthcheck:** `/api/health`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/boltdiy-ai-app-builder-auth-gateway)
