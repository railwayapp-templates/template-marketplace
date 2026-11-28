# Deploy responde.dev on Railway

Crie agentes de IA para Whatsapp com alguns cliques

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agentedev)

## About

agente.dev is a self-hosted builder for AI customer service agents on official WhatsApp. A guided setup turns your answers into a system prompt, and a dashboard lets you test the agent, edit it in plain language, add a knowledge base, and publish it. The interface is in Brazilian Portuguese.

Hosting agente.dev takes two services: the app, which runs from a prebuilt Docker image, and PostgreSQL with pgvector, which stores conversations and knowledge base embeddings on a persistent volume. The template connects them, generates the secrets, and creates a public domain. After deploying, open the domain, enter the setup token from the app's variables, and create your login. The onboarding asks for your OpenAI API key and builds the agent. Then connect a WhatsApp number in Integrações by pasting the generated webhook URL into your provider, and click Publicar. Database migrations and the background job queue start with the app, so there is no separate worker.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| evolution | `evoapicloud/evolution-api@sha256:b16e19fb447a728d0cd294d407f26df37664beef9ec4878a3c5fbff88f664fd7` | Worker |
| responde.dev | `andreprezoto/responde-dev` | Web service |
| evolution-postgres | `postgres:15.15-alpine` | Database |
| redis | `redis:7.4.7-alpine` | Database |
| pgvector | `pgvector/pgvector:pg17` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | evolution | 8080 | - |
| `LOG_LEVEL` | evolution | ERROR,WARN | - |
| `SERVER_PORT` | evolution | 8080 | - |
| `SERVER_TYPE` | evolution | http | - |
| `DEL_INSTANCE` | evolution | false | - |
| `DATABASE_PROVIDER` | evolution | postgresql | - |
| `TELEMETRY_ENABLED` | evolution | false | - |
| `CACHE_REDIS_ENABLED` | evolution | true | - |
| `AUTHENTICATION_API_KEY` | evolution | (secret) | - |
| `CACHE_REDIS_PREFIX_KEY` | evolution | responde-evolution | - |
| `WEBHOOK_GLOBAL_ENABLED` | evolution | false | - |
| `DATABASE_SAVE_DATA_CHATS` | evolution | true | - |
| `CACHE_REDIS_SAVE_INSTANCES` | evolution | false | - |
| `WEBHOOK_REQUEST_TIMEOUT_MS` | evolution | 20000 | - |
| `WEBHOOK_RETRY_MAX_ATTEMPTS` | evolution | 10 | - |
| `DATABASE_SAVE_DATA_CONTACTS` | evolution | true | - |
| `DATABASE_SAVE_DATA_HISTORIC` | evolution | false | - |
| `DATABASE_SAVE_DATA_INSTANCE` | evolution | true | - |
| `DATABASE_SAVE_MESSAGE_UPDATE` | evolution | true | - |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | evolution | true | - |
| `DATABASE_CONNECTION_CLIENT_NAME` | evolution | responde | - |
| `WEBHOOK_RETRY_INITIAL_DELAY_SECONDS` | evolution | 5 | - |
| `WEBHOOK_RETRY_USE_EXPONENTIAL_BACKOFF` | evolution | true | - |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | evolution | false | - |
| `PORT` | responde.dev | 8080 | - |
| `HOSTNAME` | responde.dev | :: | - |
| `SETUP_TOKEN` | responde.dev | (secret) | - |
| `EVOLUTION_API_KEY` | responde.dev | (secret) | - |
| `POSTGRES_DB` | evolution-postgres | evolution | - |
| `POSTGRES_USER` | evolution-postgres | (secret) | - |
| `POSTGRES_PASSWORD` | evolution-postgres | (secret) | - |
| `REDIS_PASSWORD` | redis | (secret) | - |
| `POSTGRES_DB` | pgvector | agent | Database |
| `POSTGRES_USER` | pgvector | (secret) | User |
| `POSTGRES_PASSWORD` | pgvector | (secret) | Password |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Start command:** `sh -c 'exec redis-server --bind 0.0.0.0 :: --appendonly yes --requirepass "$REDIS_PASSWORD"'`

**Category:** Starters

[View on Railway →](https://railway.com/deploy/agentedev)
