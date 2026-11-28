# Deploy LibreChat 0.8.9 on Railway

LibreChat 0.8.9: multi-provider AI chat, file search, admin set at deploy

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librechat-089)

## About

LibreChat is an open-source, ChatGPT-style chat app for many AI providers at once: OpenAI, Anthropic Claude, Google Gemini, OpenRouter, Groq, Mistral, DeepSeek, xAI and any OpenAI-compatible API. It adds agents, MCP tools, file search over your documents, conversation search, presets, and multiple users with their own keys.

LibreChat is a Node.js app backed by four services: MongoDB for users, conversations and stored keys, Meilisearch for conversation search, a RAG API that chunks and embeds uploaded files, and PostgreSQL with pgvector for the embeddings. In production it needs volumes for all data, fixed secrets so logins and stored keys survive restarts, and an admin account that only you control: with open registration, anyone who finds the URL can sign up and spend the API keys you put on the server.

This template deploys the full upstream stack on Railway's private network, creates your admin account at deploy, keeps sign-up off, and pins every image to a tested release.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| LibreChat | `ghcr.io/librechat-ai/librechat:v0.8.9` | Web service |
| Meilisearch | `getmeili/meilisearch:v1.35.1` | Database |
| RAG-API | `ghcr.io/librechat-ai/librechat-rag-api-dev-lite:v0.9.1` | Worker |
| MongoDB | `mongo:8.0.38` | Database |
| VectorDB | `pgvector/pgvector:0.8.0-pg15-trixie` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `HOST` | LibreChat | 0.0.0.0 | Listen address |
| `PORT` | LibreChat | 3080 | Port LibreChat listens on |
| `SEARCH` | LibreChat | true | Search in conversations with Meilisearch |
| `CREDS_IV` | LibreChat | - | Encryption IV for stored keys (generated, 16 bytes hex). Do not change |
| `NODE_ENV` | LibreChat | production | Node environment |
| `NO_INDEX` | LibreChat | true | Ask search engines not to index this server |
| `RAG_PORT` | LibreChat | 8000 | RAG API port |
| `APP_TITLE` | LibreChat | LibreChat | Name shown in the browser tab and on the login page |
| `CREDS_KEY` | LibreChat | - | Encrypts the API keys users store (generated, 32 bytes hex). Changing it makes stored keys unreadable |
| `ENDPOINTS` | LibreChat | openAI,agents,anthropic,google,custom | Providers shown in the model menu, in order (custom = the providers defined in LIBRECHAT_YAML) |
| `LOGIN_MAX` | LibreChat | (secret) | Login attempts per IP per LOGIN_WINDOW |
| `MONGO_URI` | LibreChat | - | MongoDB over the private network (auto-configured) |
| `GOOGLE_KEY` | LibreChat | user_provided | Optional. Google Gemini API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `JWT_SECRET` | LibreChat | (secret) | Signs login tokens and RAG API calls (generated) |
| `MEILI_HOST` | LibreChat | - | Meilisearch over the private network (auto-configured) |
| `ADMIN_EMAIL` | LibreChat | admin@example.com | Email of the admin account, created on first start. You log in with it; set your own |
| `CONFIG_PATH` | LibreChat | - | Optional. URL or path of a librechat.yaml to use instead of LIBRECHAT_YAML |
| `RAG_API_URL` | LibreChat | - | RAG API (file search) over the private network (auto-configured) |
| `TRUST_PROXY` | LibreChat | 1 | Trust Railway's proxy for client IPs (rate limits, bans) |
| `XAI_API_KEY` | LibreChat | (secret) | Optional. xAI API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `BAN_DURATION` | LibreChat | 7200000 | Ban length in ms (2 hours) |
| `BAN_INTERVAL` | LibreChat | 20 | Violation score that triggers a ban |
| `GROQ_API_KEY` | LibreChat | (secret) | Optional. Groq API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `LOGIN_WINDOW` | LibreChat | (secret) | Login window in minutes |
| `REGISTER_MAX` | LibreChat | 5 | Sign-ups per IP per REGISTER_WINDOW |
| `DEBUG_LOGGING` | LibreChat | false | Verbose logs |
| `DOMAIN_CLIENT` | LibreChat | - | Public URL (auto-configured) |
| `DOMAIN_SERVER` | LibreChat | - | Public URL (auto-configured) |
| `ADMIN_PASSWORD` | LibreChat | (secret) | Admin password (generated, 24 characters). Read it here after deploy |
| `BAN_VIOLATIONS` | LibreChat | true | Ban users and IPs that break the limits below |
| `LIBRECHAT_YAML` | LibreChat | # LibreChat configuration (librechat.yaml). Docs: https://www.librechat.ai/docs/configuration/librechat_yaml
version: 1.3.19
cache: true
interface:
  customWelcome: "Welcome to LibreChat"
registration:
  socialLogins: []
endpoints:
  custom:
    - name: "OpenRouter"
      apiKey: "${OPENROUTER_KEY}"
      baseURL: "https://openrouter.ai/api/v1"
      models:
        default: ["openrouter/auto"]
        fetch: true
      titleConvo: true
      titleModel: "current_model"
      dropParams: ["stop"]
      modelDisplayLabel: "OpenRouter"
    - name: "Groq"
      apiKey: "${GROQ_API_KEY}"
      baseURL: "https://api.groq.com/openai/v1/"
      models:
        default: ["llama-3.3-70b-versatile", "llama-3.1-8b-instant"]
        fetch: true
      titleConvo: true
      titleModel: "current_model"
      modelDisplayLabel: "Groq"
    - name: "Mistral"
      apiKey: "${MISTRAL_API_KEY}"
      baseURL: "https://api.mistral.ai/v1"
      models:
        default: ["mistral-large-latest", "mistral-small-latest"]
        fetch: true
      titleConvo: true
      titleModel: "current_model"
      dropParams: ["stop", "user", "frequency_penalty", "presence_penalty"]
      modelDisplayLabel: "Mistral"
    - name: "DeepSeek"
      apiKey: "${DEEPSEEK_API_KEY}"
      baseURL: "https://api.deepseek.com/v1"
      models:
        default: ["deepseek-chat", "deepseek-reasoner"]
        fetch: false
      titleConvo: true
      titleModel: "deepseek-chat"
      modelDisplayLabel: "DeepSeek"
    - name: "xAI"
      apiKey: "${XAI_API_KEY}"
      baseURL: "https://api.x.ai/v1"
      models:
        default: ["grok-4"]
        fetch: true
      titleConvo: true
      titleModel: "current_model"
      modelDisplayLabel: "Grok"
 | LibreChat configuration file, written to /app/librechat.yaml at start. Adds OpenRouter, Groq, Mistral, DeepSeek and xAI; edit to add providers, MCP servers or interface settings. Ignored when CONFIG_PATH is set |
| `MESSAGE_IP_MAX` | LibreChat | 40 | Messages per IP per MESSAGE_IP_WINDOW |
| `OPENAI_API_KEY` | LibreChat | (secret) | Optional. OpenAI API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `OPENROUTER_KEY` | LibreChat | user_provided | Optional. OpenRouter API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `SESSION_EXPIRY` | LibreChat | 900000 | Session length in ms (15 minutes, renewed by the refresh token) |
| `MISTRAL_API_KEY` | LibreChat | (secret) | Optional. Mistral API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `REGISTER_WINDOW` | LibreChat | 60 | Sign-up window in minutes |
| `DEEPSEEK_API_KEY` | LibreChat | (secret) | Optional. DeepSeek API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `LIMIT_MESSAGE_IP` | LibreChat | true | Limit messages per IP |
| `MEILI_MASTER_KEY` | LibreChat | - | Meilisearch key (auto-configured from the Meilisearch service) |
| `ALLOW_EMAIL_LOGIN` | LibreChat | (secret) | Email and password login |
| `ANTHROPIC_API_KEY` | LibreChat | (secret) | Optional. Anthropic API key for everyone on this server. Default user_provided: each user enters their own key in the chat UI |
| `MESSAGE_IP_WINDOW` | LibreChat | 1 | Message window in minutes |
| `ALLOW_REGISTRATION` | LibreChat | false | Let anyone with the URL sign up. Off: only the admin account exists (add users with ALLOW_REGISTRATION=true for a while, or invite them). Every signed-up user can spend the server's API keys |
| `ALLOW_SOCIAL_LOGIN` | LibreChat | (secret) | Login with Google, GitHub, Discord ... (needs OAuth app credentials, see the LibreChat docs) |
| `JWT_REFRESH_SECRET` | LibreChat | (secret) | Signs refresh tokens (generated) |
| `LIBRECHAT_START_SH` | LibreChat | set -e
mkdir -p /app/data/uploads /app/data/images
for pair in /app/uploads:/app/data/uploads /app/client/public/images:/app/data/images; do
  link=${pair%%:*}; target=${pair#*:}
  if [ ! -L "$link" ]; then
    if [ -d "$link" ]; then cp -a "$link"/. "$target"/ 2>/dev/null || true; rm -rf "$link"; fi
    ln -s "$target" "$link"
  fi
done
if [ -n "$LIBRECHAT_YAML" ]; then printf '%s\n' "$LIBRECHAT_YAML" > /app/librechat.yaml; fi
if [ -n "$ADMIN_EMAIL" ] && [ -n "$ADMIN_PASSWORD" ]; then
  if timeout 180 node config/create-user.js "$ADMIN_EMAIL" "${ADMIN_NAME:-Admin}" "${ADMIN_USERNAME:-admin}" "$ADMIN_PASSWORD" --email-verified=true </dev/null 2>&1 | grep -v -i password; then :; fi
fi
exec npm run backend
 | Start script: links uploads and images to the volume, writes LIBRECHAT_YAML, creates the admin account |
| `MEILI_NO_ANALYTICS` | LibreChat | true | Turn off Meilisearch analytics |
| `ALLOW_PASSWORD_RESET` | LibreChat | (secret) | Password reset by email (needs an email service, see the LibreChat docs) |
| `REFRESH_TOKEN_EXPIRY` | LibreChat | (secret) | Refresh token length in ms (7 days) |
| `CONCURRENT_MESSAGE_MAX` | LibreChat | 2 | Messages a user can have in flight |
| `SCHEDULES_SINGLE_PROCESS` | LibreChat | true | Scheduled agent runs need either Redis or this promise that only one LibreChat replica runs. Set false and configure USE_REDIS_STREAMS before you add replicas |
| `ALLOW_SOCIAL_REGISTRATION` | LibreChat | false | Sign up with a social login |
| `LIMIT_CONCURRENT_MESSAGES` | LibreChat | true | Limit messages a user can have in flight |
| `ALLOW_UNVERIFIED_EMAIL_LOGIN` | LibreChat | (secret) | Let users log in without email verification (no email service is configured) |
| `LIBRECHAT_TEMP_CREDENTIALS_PATH` | LibreChat | (secret) | Temporary credentials file, on the volume |
| `PORT` | Meilisearch | 7700 | Meilisearch port |
| `MEILI_ENV` | Meilisearch | production | Production mode: key required, no web preview |
| `MEILI_DB_PATH` | Meilisearch | /meili_data/data.ms | Index data on the volume |
| `MEILI_HTTP_ADDR` | Meilisearch | [::]:7700 | Listen address (IPv4 and IPv6 for the private network) |
| `MEILI_MASTER_KEY` | Meilisearch | - | Meilisearch master key (generated). LibreChat reads it from here |
| `MEILI_NO_ANALYTICS` | Meilisearch | true | Turn off Meilisearch analytics |
| `PORT` | RAG-API | 8000 | RAG API port |
| `DB_HOST` | RAG-API | - | pgvector over the private network (auto-configured) |
| `DB_PORT` | RAG-API | 5432 | pgvector port |
| `RAG_HOST` | RAG-API | 0.0.0.0 | Listen address. IPv4: uvicorn on :: listens on IPv6 only, which fails Railway's healthcheck |
| `RAG_PORT` | RAG-API | 8000 | RAG API port |
| `JWT_SECRET` | RAG-API | (secret) | Checks that calls come from LibreChat (auto-configured) |
| `POSTGRES_DB` | RAG-API | - | pgvector database (auto-configured) |
| `DEBUG_RAG_API` | RAG-API | false | Verbose logs |
| `POSTGRES_USER` | RAG-API | (secret) | pgvector user (auto-configured) |
| `EMBEDDINGS_MODEL` | RAG-API | text-embedding-3-small | Embeddings model |
| `POSTGRES_PASSWORD` | RAG-API | (secret) | pgvector password (auto-configured) |
| `RAG_OPENAI_API_KEY` | RAG-API | (secret) | OpenAI key for embeddings (file search). Defaults to LibreChat's OPENAI_API_KEY; set a key here if users bring their own chat keys |
| `EMBEDDINGS_PROVIDER` | RAG-API | openai | Embeddings provider: openai, azure, huggingface, ollama, bedrock, google_genai ... (see the rag_api docs) |
| `MONGO_PRIVATE_URL` | MongoDB | - | Private connection URL |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB root password (generated) |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB root user |
| `POSTGRES_DB` | VectorDB | rag | Database name |
| `DATABASE_URL` | VectorDB | - | Private connection URL |
| `POSTGRES_USER` | VectorDB | (secret) | Database user |
| `POSTGRES_PASSWORD` | VectorDB | (secret) | Postgres password (generated) |

## Configuration

- **Start command:** `/bin/sh -c "printenv LIBRECHAT_START_SH > /tmp/start.sh && exec sh /tmp/start.sh"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/app/data`
- **Volume:** `/meili_data`
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip_all --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`
- **Volume:** `/var/lib/postgresql/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/librechat-089)
