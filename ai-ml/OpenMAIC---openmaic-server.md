# Deploy OpenMAIC on Railway

NotebookLM-style AI classroom: slides, narration, tutor agents and quizzes

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmaic-server)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openmaic-server?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=openmaic)

[OpenMAIC](https://github.com/THU-MAIC/OpenMAIC) (Open Multi-Agent Interactive Classroom, from Tsinghua University) turns a topic or a PDF into an AI classroom: an outline, slides, quizzes and interactive pages, an AI teacher who narrates and draws on a whiteboard, and AI classmates you can ask questions and discuss with, like a NotebookLM that teaches. This template builds the pinned OpenMAIC release, runs it on its own Postgres, and puts it behind a generated access code so only you can use it and your model key.

- **Locked to you.** OpenMAIC's own `ACCESS_CODE` is generated at deploy and required: every API call without it is refused, so a stranger who finds the address can't open your courses or spend your model key. The template refuses to start without one.
- **Bring your own model key.** Set `OPENROUTER_API_KEY`, `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or `GOOGLE_API_KEY` and the template writes OpenMAIC's model configuration for you. Or leave them empty and add a provider in the app under **Settings**.
- **Two services.** OpenMAIC (Next.js, with course generation running on the server, so it carries on when you close the tab) and Postgres, which holds courses, chats, generated slides, images and narration. Uploaded documents sit on a volume.
- **A clear page instead of a crash loop.** A missing access code, a model variable that doesn't add up, a database that refuses the password or too little memory gives a page that says what to fix, and the deploy stays up.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OpenMAIC | [two-workspaces/openmaic](https://github.com/two-workspaces/openmaic) | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | OpenMAIC | 3000 | Port OpenMAIC listens on; leave it at 3000. |
| `LLM_MODEL` | OpenMAIC | - | Default model, as provider:model (e.g. openrouter:deepseek/deepseek-v4-flash, openai:gpt-5.4-mini, anthropic:claude-sonnet-4-6). Empty picks a sensible default for the first key set. |
| `ACCESS_CODE` | OpenMAIC | - | The password of this OpenMAIC, generated at deploy: open the site and enter it. Every page and API call needs it, so strangers can't use the app or your model key. Change it here and redeploy to lock everyone out. |
| `DATABASE_URL` | OpenMAIC | - | Postgres connection, wired to the bundled Postgres; leave as is. Courses, chats and generated media are stored there. |
| `GOOGLE_API_KEY` | OpenMAIC | (secret) | Google Gemini key (aistudio.google.com). |
| `OPENAI_API_KEY` | OpenMAIC | (secret) | OpenAI key. With OPENAI_BASE_URL it can be the key of any OpenAI-compatible server. |
| `ANTHROPIC_API_KEY` | OpenMAIC | (secret) | Anthropic (Claude) key. |
| `OWNER_SINGLE_USER` | OpenMAIC | (secret) | true: everyone with the access code shares one course library (a personal or team install). false: each browser gets its own library. |
| `OPENROUTER_API_KEY` | OpenMAIC | (secret) | OpenRouter key (openrouter.ai/keys): one key for DeepSeek, Gemini, GPT and Claude models. Set this or another key below, or add a provider later in OpenMAIC under Settings. |
| `OPENMAIC_SECRET_KEY` | OpenMAIC | (secret) | Encrypts the model keys you save in OpenMAIC's Model Settings; generated at deploy. Never change it, or saved keys have to be entered again. |
| `POSTGRES_DB` | Postgres | openmaic | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML · **Languages:** JavaScript, Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/openmaic-server)
