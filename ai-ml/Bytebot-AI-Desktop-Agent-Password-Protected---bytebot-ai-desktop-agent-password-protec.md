# Deploy Bytebot AI Desktop Agent (Password-Protected) on Railway

AI agent with its own Linux desktop: browses, clicks, types. Login-gated.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bytebot-ai-desktop-agent-password-protec)

## About

Bytebot is an open-source AI desktop agent: you describe a task in plain language and it does the work on its own Linux desktop, using the browser, apps and files like a person would. This community template runs the full Bytebot stack behind a password, with current model lists for Claude, OpenAI and Gemini.

Bytebot has four parts: a containerized Ubuntu desktop (XFCE, Firefox, Thunderbird, VS Code) with a control daemon, an agent that plans each step with an LLM and drives the desktop, a Next.js task UI with a live view of the desktop, and Postgres for tasks and messages. Upstream's UI has no sign-in, and through it anyone could watch and control the desktop. This template puts a password-protected gateway in front and keeps the desktop, the agent and the database on Railway's private network. The upstream repository is archived; the template pins its last published images and replaces their retired default models with configurable current ones.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| bytebot-ui | `ghcr.io/bytebot-ai/bytebot-ui:edge@sha256:492d57da67513582dd15cde892dc8b29b9a6deec62c9e2b4e2c86e168c22302f` | Worker |
| bytebot-agent | [baranberkay96/bytebot-railway](https://github.com/baranberkay96/bytebot-railway) (branch: main) (root: /services/agent) | Worker |
| Bytebot | [baranberkay96/bytebot-railway](https://github.com/baranberkay96/bytebot-railway) (branch: main) (root: /services/gateway) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| bytebot-desktop | `ghcr.io/bytebot-ai/bytebot-desktop:edge@sha256:e974e7ac93c8f755e98b8a437e5497a63175c7096b51a348f5f1d9320598a1c9` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | bytebot-ui | 9992 | UI port, private only (the Bytebot gateway is the public entry). |
| `HOSTNAME` | bytebot-ui | :: | Listen on all IPv4 and IPv6 addresses so the gateway can reach the UI. |
| `NODE_ENV` | bytebot-ui | production | Next.js production mode. |
| `BYTEBOT_AGENT_BASE_URL` | bytebot-ui | - | Agent API and task WebSocket, private network. |
| `BYTEBOT_DESKTOP_VNC_URL` | bytebot-ui | - | Desktop VNC WebSocket, private network. |
| `PORT` | bytebot-agent | 9991 | Agent API port, private only. |
| `DATABASE_URL` | bytebot-agent | - | Tasks and messages (Prisma migrations run at start). |
| `GEMINI_API_KEY` | bytebot-agent | (secret) | Optional. Google Gemini API key: Gemini models in the model picker. |
| `OPENAI_API_KEY` | bytebot-agent | (secret) | Optional. OpenAI API key: OpenAI models in the model picker. |
| `ANTHROPIC_API_KEY` | bytebot-agent | (secret) | Optional. Anthropic API key (recommended): Claude models in the model picker. At least one LLM key is needed to run tasks. |
| `BYTEBOT_GEMINI_MODELS` | bytebot-agent | gemini-3.8-flash=Gemini 3.8 Flash,gemini-3.5-flash-lite=Gemini 3.5 Flash-Lite | Gemini models offered, as model-id=Title, comma-separated. |
| `BYTEBOT_OPENAI_MODELS` | bytebot-agent | gpt-6.1-sol=GPT-6.1 Sol,gpt-6-luna=GPT-6 Luna | OpenAI models offered (Responses API), as model-id=Title, comma-separated. |
| `BYTEBOT_ANTHROPIC_MODELS` | bytebot-agent | claude-sonnet-5-5=Claude Sonnet 5.5,claude-opus-5-5=Claude Opus 5.5,claude-haiku-5-5=Claude Haiku 5.5 | Claude models offered, as model-id=Title, comma-separated. The first is the default. |
| `BYTEBOT_DESKTOP_BASE_URL` | bytebot-agent | - | Desktop control API (bytebotd), private network. |
| `PORT` | Bytebot | 8080 | Gateway port (healthcheck and public domain target). |
| `BYTEBOT_PASSWORD` | Bytebot | (secret) | Sign-in password, generated at deploy. 12-72 characters; anything else locks the site until you fix it. |
| `BYTEBOT_USERNAME` | Bytebot | (secret) | Sign-in user name (letters, digits, . _ @ -). |
| `BYTEBOT_UI_UPSTREAM` | Bytebot | - | Bytebot UI on the private network. |
| `POSTGRES_DB` | Postgres | railway | Database created on first boot; Bytebot's agent migrates it. |
| `DATABASE_URL` | Postgres | - | Private connection string (Railway convention). |
| `PG_CPU_LIMIT` | Postgres | auto | CPUs the tuning plans for. auto = the container CPU quota capped at 8. |
| `POSTGRES_USER` | Postgres | (secret) | Superuser created on first boot. |
| `PGVECTOR_TUNING` | Postgres | auto | auto = size memory and parallelism from the container limits at every boot; off = Postgres defaults. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Superuser password, generated at deploy (letters only, so it is URL-safe). Changing it later needs ALTER USER too. |
| `PG_MEMORY_LIMIT_MB` | Postgres | auto | RAM the tuning plans for. auto = the container limit capped at 8192 MB. |
| `PORT` | bytebot-desktop | 9990 | bytebotd (computer-use API and noVNC), private only. Fixed by the image. |
| `DISPLAY` | bytebot-desktop | :0 | X display of the desktop. |

## Configuration

- **Healthcheck:** `/`
- **Healthcheck:** `/tasks/models`
- **Healthcheck:** `/_gateway/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/novnc/vnc.html`

**Category:** AI/ML · **Tags:** bytebot, ai-agent, computer-use, desktop-agent, browser-automation · **Languages:** Shell, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/bytebot-ai-desktop-agent-password-protec)
