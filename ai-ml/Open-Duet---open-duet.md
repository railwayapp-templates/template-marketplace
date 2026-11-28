# Deploy Open Duet on Railway

Open Dots (OpenDots): private OpenDuet agents, routines, Claude and Codex.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-duet)

## About

For an experimental personal AI workspace in a browser on Railway, use [Open Duet](https://railway.com/deploy/open-duet), formerly Open Dots/OpenDots. It deploys a protected single-owner service with persistent agents, conversations, memory, routines and approval settings. Configure a working engine before the first chat: the OpenAI-compatible settings accept an endpoint and key, while installed Claude Code/Codex engines need their own authentication. Installation does not automatically sign you into those providers.

The template deploys one protected, single-owner service with a persistent `/data` volume. The first owner is initialized automatically through the application's own authentication storage. After deployment, open the generated HTTPS domain and sign in using `APP_PASSWORD` from the Railway service variables. No model API key is required to deploy or sign in.

Open **Chat** after signing in. A first-run screen offers OpenAI, OpenRouter (including Claude models) and other OpenAI-compatible endpoints. Choose a provider, model and API key, then select **Save and use this engine**. The configured engine is selected for new plain chats; existing conversations keep their own engine. Keys use the native encrypted credential store. No terminal login is needed for API chat.

You can also supply `OPENAI_API_KEY` or `OPENROUTER_API_KEY` in Railway before or after deployment. Startup imports the key into encrypted storage. `LLM_PROVIDER` defaults to `auto`; `LLM_MODEL` optionally overrides the provider default. Custom providers use `LLM_PROVIDER=custom`, `LLM_BASE_URL`, `LLM_MODEL` and an optional `LLM_API_KEY`. Explicit Railway model settings take priority at startup. Removing the variables does not delete the saved encrypted key; use **Settings → Engines → Forget settings** to remove it.

The API engine supports chat and memory, not command execution or file edits. For those tools, authenticate the installed Claude Code or Codex CLI **inside the Railway service**, then choose that engine. Model billing is separate from Railway hosting.

The SQLite database, workspaces, attachments, decision log and engine sign-ins are stored under `/data`. A generated `ENCRYPTION_SECRET` supplies a stable credential-encryption key. Keep it unchanged and back it up separately. Restarting preserves an existing owner rather than resetting their password.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open Duet (Open Dots) | [XavTo/Open-Duet-Railway](https://github.com/XavTo/Open-Duet-Railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOME` | /data | Persistent engine sign-ins and runtime home. |
| `PORT` | 8000 | Public HTTP port; keep 8000. |
| `LLM_MODEL` | - | Optional model ID. Empty selects gpt-5.4-mini for OpenAI or openai/gpt-5.4-mini for OpenRouter. Required for a custom endpoint. |
| `LLM_API_KEY` | (secret) | Optional API key for LLM_BASE_URL. Provider-specific keys are never automatically sent to this custom address. |
| `SQLITE_PATH` | /data/open-dots.db | Persistent SQLite database file. |
| `APP_PASSWORD` | (secret) | Generated owner passphrase for first login. Bootstrap only initializes a missing account; restarts do not reset existing passwords. |
| `LLM_BASE_URL` | - | Custom compatible API base URL, including /v1 if required. Set LLM_PROVIDER=custom and LLM_MODEL. Never put a key in this URL. |
| `LLM_PROVIDER` | auto | Chat provider: auto, openai, openrouter, or custom. Auto uses OpenAI first when both provider keys are set. |
| `TRUSTED_HOSTS` | - | Allowed application hosts plus Railway healthcheck. Keep the deployment domain and healthcheck.railway.app. |
| `LOOPBACK_TRUST` | off | Keep off: HTTP access requires native authentication. |
| `OPENAI_API_KEY` | (secret) | Optional OpenAI API key for automatic chat setup at startup. Leave empty to configure your provider securely in Chat. |
| `DATABASE_BACKEND` | sqlite | SQLite single-writer database on the persistent /data volume. |
| `FRONTEND_ORIGINS` | - | Allowed browser origins. Keep aligned with OPEN_DOTS_PUBLIC_URL. |
| `ENCRYPTION_SECRET` | (secret) | Generated stable seed for credential encryption. Back up separately and do not change on an existing volume. |
| `OPENROUTER_API_KEY` | (secret) | Optional OpenRouter API key, including access to Claude and other compatible chat models. Leave empty to configure in Chat. |
| `LOCAL_TOOLS_ENABLED` | true | Enable workspace tools through upstream approval prompts. No Docker computer is provisioned. |
| `OPEN_DOTS_PUBLIC_URL` | - | Public HTTPS origin of this deployment. Update this and the origin/host variables when adding a custom domain. |
| `LOCAL_EXECUTION_ENABLED` | true | Allow authenticated owner/device sessions to use installed model engines. |

## Configuration

- **Healthcheck:** `/api/v1/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** Python, Dockerfile, TypeScript

[View on Railway →](https://railway.com/deploy/open-duet)
