# Deploy WhatsApp AI Bot: Evolution API 2.3 + LiteLLM 1.110 on Railway

WhatsApp AI bot without n8n: Evolution API + LiteLLM, any LLM provider

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whatsapp-ai-bot-evolution-api-23-litellm)

## About

WhatsApp AI Bot puts an LLM on your WhatsApp number in one click, without n8n. Evolution API connects the number by QR code or pairing code, like WhatsApp Web, with no Meta Business approval. Its built-in OpenAI bot answers every chat, and LiteLLM lets that bot use any provider: OpenAI, Anthropic, Gemini, OpenRouter and 100+ more, with one API key.

Evolution API is a Node.js service that keeps WhatsApp sessions open and exposes them as a REST API with a web manager. Its OpenAI integration answers incoming messages with a chat completion model, keeps each chat's recent history and supports a system prompt, keywords, session expiry and human takeover. LiteLLM is an OpenAI-compatible gateway with virtual keys, budgets, spend logs and an admin UI.

This template deploys both on Railway's private network: Evolution API with its own PostgreSQL and Redis, and LiteLLM with its own PostgreSQL. Evolution API's OpenAI client is already pointed at LiteLLM's private address, so you only add a provider key and a bot.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Evolution API | `evoapicloud/evolution-api:v2.3.8` | Web service |
| LiteLLM Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Evolution Redis | `redis:8.12` | Database |
| LiteLLM | `litellm/litellm-database:v1.110.3` | Web service |
| Evolution Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | Evolution API | UTC | Time zone (the image defaults to America/Sao_Paulo) |
| `PORT` | Evolution API | 8080 | Port Evolution API listens on |
| `LANGUAGE` | Evolution API | en | Manager and message language |
| `LOG_LEVEL` | Evolution API | ERROR,WARN,INFO,LOG,WEBHOOKS | Log levels to print |
| `SERVER_URL` | Evolution API | - | Public URL of this service, used in webhooks and media links |
| `CORS_ORIGIN` | Evolution API | * | Allowed browser origins |
| `LOG_BAILEYS` | Evolution API | error | WhatsApp library log level |
| `SERVER_PORT` | Evolution API | - | Same as PORT |
| `SERVER_TYPE` | Evolution API | http | Plain HTTP inside Railway; Railway terminates TLS |
| `DEL_INSTANCE` | Evolution API | false | Minutes before a disconnected instance is deleted; false keeps it |
| `OPENAI_ENABLED` | Evolution API | true | Turn on the built-in OpenAI bot (Integrations > OpenAI in the manager, /openai/* in the API) |
| `CACHE_REDIS_URI` | Evolution API | - | Redis connection URL (private network) |
| `OPENAI_BASE_URL` | Evolution API | - | OpenAI-compatible endpoint the OpenAI bot calls: LiteLLM over the private network (auto-configured). Remove it to call api.openai.com directly |
| `DATABASE_PROVIDER` | Evolution API | postgresql | Database type |
| `TELEMETRY_ENABLED` | Evolution API | false | Send usage telemetry to the Evolution API project |
| `CACHE_LOCAL_ENABLED` | Evolution API | false | In-memory cache (off; Redis is used) |
| `CACHE_REDIS_ENABLED` | Evolution API | true | Use Redis for cache |
| `AUTHENTICATION_API_KEY` | Evolution API | (secret) | Global API key (generated). Send it as the apikey header and use it to log in to the manager at /manager |
| `CACHE_REDIS_PREFIX_KEY` | Evolution API | evolution | Prefix for Redis keys |
| `DATABASE_CONNECTION_URI` | Evolution API | - | Postgres connection URL (private network) |
| `DATABASE_SAVE_DATA_CHATS` | Evolution API | true | Store chats |
| `DATABASE_SAVE_DATA_LABELS` | Evolution API | true | Store labels |
| `CACHE_REDIS_SAVE_INSTANCES` | Evolution API | false | Keep WhatsApp sessions in Postgres, not Redis |
| `DATABASE_SAVE_DATA_CONTACTS` | Evolution API | true | Store contacts |
| `DATABASE_SAVE_DATA_HISTORIC` | Evolution API | true | Store history synced from the phone |
| `DATABASE_SAVE_DATA_INSTANCE` | Evolution API | true | Store instances in Postgres |
| `DATABASE_SAVE_MESSAGE_UPDATE` | Evolution API | true | Store message status updates |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | Evolution API | true | Store new messages |
| `DATABASE_CONNECTION_CLIENT_NAME` | Evolution API | evolution | Name of this installation in the database |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | Evolution API | true | Show instances in fetchInstances |
| `POSTGRES_DB` | LiteLLM Postgres | railway | Database name |
| `DATABASE_URL` | LiteLLM Postgres | - | Private connection URL |
| `POSTGRES_USER` | LiteLLM Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | LiteLLM Postgres | (secret) | Postgres password (generated) |
| `REDISHOST` | Evolution Redis | - | Private host name (auto-configured) |
| `REDISPORT` | Evolution Redis | 6379 | Redis port |
| `REDISUSER` | Evolution Redis | default | Redis user |
| `REDIS_URL` | Evolution Redis | - | Private connection URL |
| `REDISPASSWORD` | Evolution Redis | (secret) | Same as REDIS_PASSWORD |
| `REDIS_PASSWORD` | Evolution Redis | (secret) | Redis password (generated) |
| `PORT` | LiteLLM | 4000 | Port the proxy listens on |
| `UI_PASSWORD` | LiteLLM | (secret) | LiteLLM admin UI password (generated) |
| `UI_USERNAME` | LiteLLM | (secret) | LiteLLM admin UI user (/ui) |
| `DATABASE_URL` | LiteLLM | - | LiteLLM Postgres: virtual keys, models, spend logs (auto-configured) |
| `GEMINI_API_KEY` | LiteLLM | (secret) | Google AI Studio key, for models like gemini/gemini-2.5-flash. Set at least one provider key |
| `LITELLM_CONFIG` | LiteLLM | # Any model name is passed through to its provider: gpt-4o-mini, anthropic/claude-haiku-4-5,
# gemini/gemini-2.5-flash, openrouter/<vendor>/<model>, ... The provider key comes from the
# matching *_API_KEY variable. Models added in the LiteLLM UI (stored in Postgres) take precedence.
model_list:
  - model_name: "*"
    litellm_params:
      model: "*"
litellm_settings:
  drop_params: true
 | LiteLLM proxy config, written to /tmp/litellm.yaml on start (wildcard model passthrough) |
| `OPENAI_API_KEY` | LiteLLM | (secret) | OpenAI key, for models like gpt-4o-mini. Set at least one provider key |
| `LITELLM_SALT_KEY` | LiteLLM | - | Encrypts provider keys stored in the database (generated). Never change it after the first deploy |
| `ANTHROPIC_API_KEY` | LiteLLM | (secret) | Anthropic key, for models like anthropic/claude-haiku-4-5. Set at least one provider key |
| `STORE_MODEL_IN_DB` | LiteLLM | True | Keep models and virtual keys added in the UI or API in LiteLLM Postgres |
| `LITELLM_MASTER_KEY` | LiteLLM | - | Admin key for the LiteLLM API (generated). Use it to create one virtual key per WhatsApp instance; don't paste it into Evolution |
| `OPENROUTER_API_KEY` | LiteLLM | (secret) | OpenRouter key, for models like openrouter/meta-llama/llama-3.3-70b-instruct. Set at least one provider key |
| `LITELLM_LOCAL_MODEL_COST_MAP` | LiteLLM | True | Use the model price list bundled in the image instead of downloading it at start |
| `POSTGRES_DB` | Evolution Postgres | railway | Database name |
| `DATABASE_URL` | Evolution Postgres | - | Private connection URL |
| `POSTGRES_USER` | Evolution Postgres | (secret) | Database user |
| `POSTGRES_PASSWORD` | Evolution Postgres | (secret) | Postgres password (generated) |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/evolution/instances`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --appendonly yes --maxmemory-policy noeviction --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`
- **Start command:** `/bin/sh -c "printenv LITELLM_CONFIG > /tmp/litellm.yaml && exec docker/prod_entrypoint.sh --config /tmp/litellm.yaml --port $PORT"`
- **Healthcheck:** `/health/liveliness`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/whatsapp-ai-bot-evolution-api-23-litellm)
