# Deploy DeerFlow on Railway

ByteDance's deep research super agent: web research, reports, memory

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deep-research)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/deep-research?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=deerflow)

[DeerFlow](https://github.com/bytedance/deer-flow) is ByteDance's open-source deep research agent ("super agent harness"). You give it a question; it plans the research, searches the web, reads the pages, keeps notes and writes a sourced report, with sub-agents for the parallel parts. It remembers what it learns about you across conversations, takes skills and MCP servers, and works with any OpenAI-compatible model. It is licensed MIT. This template runs DeerFlow 2.2.0 on Railway: the web app and the Gateway (the agent runtime), with an admin login from the first boot.

This is a community template, not made or supported by ByteDance.

Before deploying, paste an [OpenRouter key](https://openrouter.ai/keys) into `LLM_API_KEY` on the **Gateway** service. The default model is `deepseek/deepseek-v4.1-flash` (cheap, with tool calls); set `LLM_MODEL` to any OpenRouter model id, or a comma-separated list to pick from in the chat. For another OpenAI-compatible provider (OpenAI, DeepSeek, a vLLM server), set `LLM_BASE_URL` and `LLM_MODEL` too.

Deploy and wait for both green checks (the first boot creates the database). The Gateway needs 1 GB of memory, which Railway's default limits allow. Open the **DeerFlow** service's domain and sign in with `ADMIN_EMAIL` (default `admin@example.com`) and the generated `ADMIN_PASSWORD`, both on the Gateway service's **Variables** tab.

**Who can use it:** only accounts on your instance. Sign-up is closed: the admin adds people from the settings, or set `ALLOW_SIGNUP=true` to let anyone who opens the site register (every account runs the agent on your model key). Upstream's first-run setup page, which lets the first visitor become admin, never appears, because the admin exists before the site answers.

**No shell for the agent:** DeerFlow can run commands on the server it runs on, which upstream keeps off unless you opt in, because its local sandbox is not an isolation boundary. This template removes the bash tool entirely. Research, reading pages, writing files and reports, memory, skills and MCP servers all work without it.

**Lost the password:** set `ADMIN_PASSWORD` to a new value and `ADMIN_PASSWORD_RESET=true`, redeploy the Gateway, sign in, then set `ADMIN_PASSWORD_RESET` back to `false`.

**Search:** without a key DeerFlow searches with DuckDuckGo and reads pages through Jina. A `TAVILY_API_KEY` switches search to Tavily, which is more reliable from cloud servers; a `JINA_API_KEY` raises Jina's limits.

**Costs:** a deep research run makes many model calls (planning, every search step, sub-agents, the report). Watch your provider's usage page the first days.

**Your data:** conversations, memory, uploads, generated files, MCP settings and the user accounts live in SQLite on the Gateway's volume. Redeploys keep them.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| DeerFlow | `ghcr.io/two-workspaces/deerflow-web:2988ba1` | Web service |
| Gateway | `ghcr.io/two-workspaces/deerflow-gateway:2988ba1` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | DeerFlow | 8080 | Port of the web app; its Railway domain points here. Leave it at 8080. |
| `GATEWAY_URL` | DeerFlow | - | The Gateway over the private network. Leave as is. |
| `PORT` | Gateway | 8001 | Port of the Gateway on the private network. Leave it at 8001. |
| `LLM_MODEL` | Gateway | deepseek/deepseek-v4.1-flash | Model id(s) at your provider, comma-separated; the first is the default and the rest can be picked in the chat. Must support tool calls. |
| `ADMIN_EMAIL` | Gateway | admin@example.com | The email you sign in with. The admin account is created with it on the first boot. |
| `LLM_API_KEY` | Gateway | (secret) | Required. Your model provider key. By default an OpenRouter key (https://openrouter.ai/keys); for another OpenAI-compatible provider also set LLM_BASE_URL and LLM_MODEL. |
| `ALLOW_SIGNUP` | Gateway | false | Set to true to let anyone who opens the site create an account (they can then run the agent on your model key). The admin can add users either way. |
| `JINA_API_KEY` | Gateway | (secret) | Optional: a Jina key for higher page-reading limits. |
| `LLM_BASE_URL` | Gateway | https://openrouter.ai/api/v1 | OpenAI-compatible endpoint of your provider, e.g. https://api.openai.com/v1 or https://api.deepseek.com/v1. |
| `ADMIN_PASSWORD` | Gateway | (secret) | Generated admin password; copy it from here to sign in. Only used on the first boot (see ADMIN_PASSWORD_RESET). |
| `TAVILY_API_KEY` | Gateway | (secret) | Optional: a Tavily key for web search. Without it DeerFlow searches with DuckDuckGo. |
| `AUTH_JWT_SECRET` | Gateway | (secret) | Generated key that signs sign-in sessions. Changing it signs everyone out. |
| `ADMIN_PASSWORD_RESET` | Gateway | (secret) | Set to true and redeploy to make the admin sign in with ADMIN_PASSWORD again (e.g. a lost password); then set it back to false. |
| `AUTH_TRUSTED_PROXIES` | Gateway | - | The web service, whose X-Real-IP header the login lockout trusts. Leave as is. |
| `GATEWAY_CORS_ORIGINS` | Gateway | - | The site's address, allowed to sign in. Add your custom domain here (comma-separated) when you set one. |

## Configuration

- **Healthcheck:** `/railway-health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/health`
- **Volume:** `/app/backend/.deer-flow`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deep-research)
