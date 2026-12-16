# Deploy WhatsApp Bot on Railway

Robô de WhatsApp com a API oficial da Meta. Guia em português.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/whatsapp-bot)

## About

Robô de WhatsApp pronto para usar, com a **API oficial da Meta** (Cloud API). Recebe mensagens por um webhook com assinatura conferida, guarda tudo no PostgreSQL, responde sozinho, respeita quem pede SAIR e oferece uma API simples para enviar textos e modelos. Guia completo em português.

*English: ready-to-run bot for the official WhatsApp Cloud API, with signed webhook, auto-reply, STOP/START opt-out and a send API. Reply texts and keywords can be changed to any language.*

O template instala um serviço em Node.js e um banco PostgreSQL; as tabelas são criadas sozinhas. Você precisa de um app na Meta com o produto WhatsApp, e o número de teste gratuito da Meta já serve para experimentar. Depois de instalar, use `https://SEU-DOMINIO/webhook` como webhook na Meta, com o token gerado, e assine o campo `messages`. Falta então ligar a conta do WhatsApp ao app (`POST /{WABA_ID}/subscribed_apps`): sem isso nenhuma mensagem chega, mesmo aparecendo na tela de teste da Meta. O guia mostra cada passo.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:18` | Database |
| WhatsApp Bot | [Breno-Andrucioli/whatsapp-webhook-bot](https://github.com/Breno-Andrucioli/whatsapp-webhook-bot) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | Postgres | railway | Default database created when image is started. |
| `DATABASE_URL` | Postgres | - | URL to connect to Postgres database. |
| `POSTGRES_USER` | Postgres | (secret) | User to connect to Postgres DB |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Password to connect to DB |
| `API_KEY` | WhatsApp Bot | (secret) | Gerada para você. É a senha para usar a API do robô (Authorization: Bearer). |
| `NODE_ENV` | WhatsApp Bot | production | Deixe como production: o robô recusa eventos sem assinatura da Meta. |
| `WA_TOKEN` | WhatsApp Bot | (secret) | Token permanente de usuário do sistema, com whatsapp_business_messaging e whatsapp_business_management. |
| `FORWARD_URL` | WhatsApp Bot | - | Opcional: endereço do seu sistema, que recebe cada mensagem em JSON. |
| `DATABASE_URL` | WhatsApp Bot | - | Conexão com o PostgreSQL. Já vem preenchida, não mude. |
| `WA_APP_SECRET` | WhatsApp Bot | (secret) | Na Meta: Configurações do app > Básico > Chave Secreta do Aplicativo. |
| `FORWARD_SECRET` | WhatsApp Bot | (secret) | Gerado para você. Assina o que vai para FORWARD_URL (cabeçalho X-Signature-256). |
| `AUTO_REPLY_TEXT` | WhatsApp Bot | - | Texto da resposta automática. Vazio = desligada. |
| `WA_VERIFY_TOKEN` | WhatsApp Bot | (secret) | Gerado para você. Cole o mesmo valor na Meta, em WhatsApp > Configuração > Verificar token. |
| `WA_PHONE_NUMBER_ID` | WhatsApp Bot | - | Na Meta: Configuração da API > Identificação do número de telefone (não é o número em si). |
| `STORE_MESSAGE_CONTENT` | WhatsApp Bot | true | Use false para não guardar nome nem texto das mensagens. |
| `AUTO_REPLY_INTERVAL_HOURS` | WhatsApp Bot | 24 | Mínimo de horas entre duas respostas automáticas para a mesma pessoa. |

## Configuration

- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Bots · **Languages:** JavaScript

[View on Railway →](https://railway.com/deploy/whatsapp-bot)
