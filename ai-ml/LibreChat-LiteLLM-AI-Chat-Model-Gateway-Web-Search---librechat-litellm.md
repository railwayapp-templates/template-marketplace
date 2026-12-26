# Deploy LibreChat + LiteLLM: AI Chat, Model Gateway, Web Search on Railway

Private AI chat for your team with one gateway for every model and search.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/librechat-litellm)

## About

![LibreChat logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/librechat.png)

This template gives your team a private AI chat with three parts already connected. **LibreChat** is the open source chat app, with agents, file uploads and message search. **LiteLLM** is a gateway that holds your provider keys and offers every model through one address. **SearXNG** is a search engine that lets the AI look things up on the web without a search API key. You add a model in LiteLLM and it appears in LibreChat. Versions are pinned: LibreChat v0.8.9 and LiteLLM v1.115.0. In our tests the whole project used about 3 GB of memory while idle.

---

**All models in one place.** OpenAI, Anthropic, Google, Mistral, Groq, OpenRouter, Ollama and many more.

**Costs you can see.** LiteLLM records the tokens and spending of each model and key.

**Web search included.** SearXNG finds the pages. No search key is needed.

**Closed by default.** Sign-up is off, and the databases and SearXNG are private.

**Your data stays with you.** Chats and files are stored in your own Railway project.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Meilisearch | `getmeili/meilisearch:v1.35.1` | Database |
| LibreChat | `ghcr.io/librechat-ai/librechat:v0.8.9` | Web service |
| SearXNG | `searxng/searxng:2026.12.23-83df62b08` | Worker |
| MongoDB | `mongo:8.0.20` | Database |
| Postgres | `postgres:17.7-alpine` | Database |
| LiteLLM | `ghcr.io/berriai/litellm:v1.115.0` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MEILI_ENV` | Meilisearch | production | production means every request needs the key. |
| `MEILI_HTTP_ADDR` | Meilisearch | [::]:7700 | Address and port Meilisearch listens on. |
| `MEILI_MASTER_KEY` | Meilisearch | - | Secret key LibreChat uses to reach Meilisearch. Generated for you. |
| `MEILI_NO_ANALYTICS` | Meilisearch | true | true turns off anonymous usage reports. |
| `HOST` | LibreChat | :: | Network address the app listens on. |
| `PORT` | LibreChat | 3080 | Port of the chat app. Railway's health check uses it too. |
| `SEARCH` | LibreChat | true | true turns on search through old chats. |
| `CREDS_IV` | LibreChat | - | Second part of the encryption key. Must be 32 hex characters. |
| `CREDS_KEY` | LibreChat | - | Encrypts saved keys. Must be 64 hex characters. Do not change it later. |
| `ENDPOINTS` | LibreChat | custom,agents | Menu entries shown in the chat: LiteLLM models and agents. |
| `MONGO_URI` | LibreChat | - | Private address of MongoDB. |
| `AWS_REGION` | LibreChat | - | Region of the bucket. |
| `JWT_SECRET` | LibreChat | (secret) | Signs logins. Generated for you. |
| `MEILI_HOST` | LibreChat | - | Private address of Meilisearch. |
| `ADMIN_EMAIL` | LibreChat | admin@example.com | Email address for your first sign-in. Put your own here before deploying. |
| `CONFIG_PATH` | LibreChat | /tmp/librechat.yaml | Where the configuration file is written on start. |
| `TRUST_PROXY` | LibreChat | 1 | Number of proxies in front of the app. 1 is right for Railway. |
| `DOMAIN_CLIENT` | LibreChat | - | Public address of the chat. Change it if you add a custom domain. |
| `DOMAIN_SERVER` | LibreChat | - | Public address of the server. Use the same value as DOMAIN_CLIENT. |
| `ADMIN_PASSWORD` | LibreChat | (secret) | Password for your first sign-in. Generated for you. |
| `LIBRECHAT_YAML` | LibreChat | version: 1.3.19
cache: true
fileStrategy: s3
interface:
  webSearch: true
endpoints:
  custom:
    - name: LiteLLM
      apiKey: "${LITELLM_API_KEY}"
      baseURL: "${LITELLM_BASE_URL}"
      models:
        default: ["add-a-model-in-litellm"]
        fetch: true
      titleConvo: true
      titleModel: current_model
      modelDisplayLabel: LiteLLM
webSearch:
  searchProvider: searxng
  searxngInstanceUrl: "${SEARXNG_INSTANCE_URL}"
  scraperProvider: keenable
  rerankerType: none
  safeSearch: 1
  allowedAddresses:
    - "searxng.railway.internal:8080"
 | The LibreChat configuration file. Edit it to change models, search or the interface. |
| `AWS_BUCKET_NAME` | LibreChat | - | Name of the bucket. |
| `LITELLM_API_KEY` | LibreChat | (secret) | Key LibreChat uses at the gateway. You can replace it with a virtual key. |
| `AWS_ENDPOINT_URL` | LibreChat | - | Address of the bucket for uploads. |
| `LITELLM_BASE_URL` | LibreChat | - | Private address of the LiteLLM gateway. |
| `MEILI_MASTER_KEY` | LibreChat | - | Key for Meilisearch, taken from that service. |
| `ALLOW_EMAIL_LOGIN` | LibreChat | (secret) | true allows sign-in with email and password. |
| `AWS_ACCESS_KEY_ID` | LibreChat | - | Access key of the bucket. |
| `ALLOW_REGISTRATION` | LibreChat | false | true lets visitors create accounts. Keep false for a private chat. |
| `ALLOW_SOCIAL_LOGIN` | LibreChat | (secret) | true allows Google, GitHub and similar logins after you set them up. |
| `JWT_REFRESH_SECRET` | LibreChat | (secret) | Signs long-lasting logins. Generated for you. |
| `SEARXNG_INSTANCE_URL` | LibreChat | - | Private address of the SearXNG web search. |
| `AWS_SECRET_ACCESS_KEY` | LibreChat | (secret) | Secret key of the bucket. |
| `SCHEDULES_SINGLE_PROCESS` | LibreChat | true | true turns on scheduled tasks. Keep one replica of this service. |
| `GRANIAN_HOST` | SearXNG | :: | Network address the web server listens on. |
| `GRANIAN_PORT` | SearXNG | 8080 | Port the web server listens on. |
| `SEARXNG_SECRET` | SearXNG | (secret) | Internal secret of SearXNG. Generated for you. |
| `SEARXNG_SETTINGS` | SearXNG | use_default_settings: true
server:
  limiter: false
  image_proxy: false
search:
  safe_search: 1
  formats:
    - html
    - json
 | SearXNG settings file. The JSON format must stay on for LibreChat. |
| `SEARXNG_CONTACT_URL` | SearXNG | - | Contact address SearXNG shows to sources such as Wikipedia. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | MongoDB admin password. Generated for you. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | MongoDB admin user name. |
| `POSTGRES_DB` | Postgres | litellm | Database for LiteLLM, created on first start. |
| `POSTGRES_USER` | Postgres | (secret) | Database user name. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Database password. Generated for you. |
| `PORT` | LiteLLM | 4000 | Port of the gateway. Railway's health check uses it too. |
| `UI_PASSWORD` | LiteLLM | (secret) | Password for the admin page at /ui. Generated for you. |
| `UI_USERNAME` | LiteLLM | (secret) | User name for the admin page at /ui. |
| `DATABASE_URL` | LiteLLM | - | Private address of the LiteLLM database. |
| `PROXY_BASE_URL` | LiteLLM | - | Public address of the gateway. Change it if you add a custom domain. |
| `LITELLM_SALT_KEY` | LiteLLM | - | Encrypts your saved provider keys. Never change it after the first start. |
| `STORE_MODEL_IN_DB` | LiteLLM | True | True lets you add models in the admin page. |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Main key with full access to the gateway. Generated for you. Keep it secret. |

## Configuration

- **Volume:** `/meili_data`
- **Start command:** `/bin/sh -c "printenv LIBRECHAT_YAML > /tmp/librechat.yaml; (cd /app && node config/create-user.js $ADMIN_EMAIL Admin admin $ADMIN_PASSWORD --email-verified=true || true); cd /app/api && exec node server/index.js"`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS
- **Start command:** `/bin/sh -c "printenv SEARXNG_SETTINGS > /etc/searxng/settings.yml && exec /usr/local/searxng/entrypoint.sh"`
- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip_all`
- **Volume:** `/data/db`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/app/docker-entrypoint.sh --port 4000 --host 0.0.0.0`
- **Healthcheck:** `/health/liveliness`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/librechat-litellm)
