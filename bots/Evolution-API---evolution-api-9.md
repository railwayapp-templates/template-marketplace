# Deploy Evolution API on Railway

WhatsApp REST API with Postgres, Redis and persistent sessions

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/evolution-api-9)

## About

Evolution API is an open-source WhatsApp REST API built on Baileys. It lets you connect WhatsApp numbers by QR code and send and receive messages, media, buttons and lists through a simple HTTP API, with incoming events delivered by webhooks.

Hosting Evolution API requires a PostgreSQL database to store instances, contacts and chats, and a Redis cache for fast session handling. This template deploys the official `evoapicloud/evolution-api:latest` image with both services already wired through Railway's private network, a persistent volume for WhatsApp sessions (so numbers stay connected across redeploys) and a randomly generated global API key. A single deployment can manage multiple WhatsApp instances, each with its own token and webhook.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| evoapicloud/evolution-api:latest | `evoapicloud/evolution-api:latest` | Web service |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| Redis | `redis:8.2` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | evoapicloud/evolution-api:latest | 8080 | Porta em que o Railway expõe o serviço |
| `LANGUAGE` | evoapicloud/evolution-api:latest | pt-BR | Idioma das mensagens da API |
| `LOG_LEVEL` | evoapicloud/evolution-api:latest | ERROR,WARN,INFO | Nível dos logs (menos ruído nos logs do Railway) |
| `SERVER_URL` | evoapicloud/evolution-api:latest | - | URL pública da API (usada nos links e no manager) |
| `SERVER_PORT` | evoapicloud/evolution-api:latest | 8080 | Porta interna da Evolution API |
| `DEL_INSTANCE` | evoapicloud/evolution-api:latest | false | Não apaga instâncias desconectadas automaticamente |
| `QRCODE_LIMIT` | evoapicloud/evolution-api:latest | 30 | Quantas vezes o QR code é renovado antes de expirar |
| `CACHE_REDIS_URI` | evoapicloud/evolution-api:latest | - | Conexão com o Redis do template (family=0 aceita IPv4 e IPv6) |
| `DATABASE_ENABLED` | evoapicloud/evolution-api:latest | true | Liga o banco de dados |
| `DATABASE_PROVIDER` | evoapicloud/evolution-api:latest | postgresql | Tipo de banco |
| `AUTHENTICATION_TYPE` | evoapicloud/evolution-api:latest | apikey | Autenticação por chave |
| `CACHE_LOCAL_ENABLED` | evoapicloud/evolution-api:latest | false | Desliga o cache em memória (o Redis já faz isso) |
| `CACHE_REDIS_ENABLED` | evoapicloud/evolution-api:latest | true | Liga o cache no Redis |
| `AUTHENTICATION_API_KEY` | evoapicloud/evolution-api:latest | (secret) | Chave global da API (gerada em cada deploy do template) |
| `CACHE_REDIS_PREFIX_KEY` | evoapicloud/evolution-api:latest | evolution | Prefixo das chaves no Redis |
| `WEBHOOK_GLOBAL_ENABLED` | evoapicloud/evolution-api:latest | false | Webhook global desligado (cada instância define o seu) |
| `DATABASE_CONNECTION_URI` | evoapicloud/evolution-api:latest | - | Conexão com o Postgres do template (rede privada) |
| `DATABASE_SAVE_DATA_CHATS` | evoapicloud/evolution-api:latest | true | Salva as conversas |
| `CONFIG_SESSION_PHONE_NAME` | evoapicloud/evolution-api:latest | Chrome | Navegador que aparece em Aparelhos conectados |
| `DATABASE_SAVE_DATA_LABELS` | evoapicloud/evolution-api:latest | false | Salva as etiquetas (WhatsApp Business) |
| `CACHE_REDIS_SAVE_INSTANCES` | evoapicloud/evolution-api:latest | false | Sessões ficam no volume, não no Redis |
| `CONFIG_SESSION_PHONE_CLIENT` | evoapicloud/evolution-api:latest | Evolution API | Nome que aparece em Aparelhos conectados no WhatsApp |
| `DATABASE_SAVE_DATA_CONTACTS` | evoapicloud/evolution-api:latest | true | Salva os contatos |
| `DATABASE_SAVE_DATA_HISTORIC` | evoapicloud/evolution-api:latest | false | Importa o histórico antigo ao conectar um número |
| `DATABASE_SAVE_DATA_INSTANCE` | evoapicloud/evolution-api:latest | true | Salva os dados das instâncias |
| `DATABASE_SAVE_MESSAGE_UPDATE` | evoapicloud/evolution-api:latest | false | Salva atualizações de status das mensagens (entregue, lida) |
| `DATABASE_SAVE_DATA_NEW_MESSAGE` | evoapicloud/evolution-api:latest | false | Salva cada mensagem recebida/enviada (true = banco cresce bastante) |
| `DATABASE_CONNECTION_CLIENT_NAME` | evoapicloud/evolution-api:latest | evolution | Identificador desta instalação no banco |
| `AUTHENTICATION_EXPOSE_IN_FETCH_INSTANCES` | evoapicloud/evolution-api:latest | true | Mostra o token de cada instância ao listar instâncias |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `REDISHOST` | Redis | - | Private network hostname of the Redis service, only resolvable from services in the same environment |
| `REDISPORT` | Redis | 6379 | Port that Redis listens on |
| `REDISUSER` | Redis | default | Username for authenticating with Redis |
| `REDIS_URL` | Redis | - | Connection string for connecting to Redis using the private network |
| `REDISPASSWORD` | Redis | (secret) | Alias of REDIS_PASSWORD for clients that expect the unseparated name |
| `REDIS_PASSWORD` | Redis | (secret) | Randomly generated password for authenticating with Redis |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -c "rm -rf $RAILWAY_VOLUME_MOUNT_PATH/lost+found/ && exec docker-entrypoint.sh redis-server --requirepass $REDIS_PASSWORD --save 60 1 --dir $RAILWAY_VOLUME_MOUNT_PATH"`
- **Volume:** `/data`

**Category:** Bots

[View on Railway →](https://railway.com/deploy/evolution-api-9)
