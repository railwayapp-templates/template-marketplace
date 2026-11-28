# Deploy Tabby AI Code Assistant on Railway

TabbyML Self-hosted AI code completion server using OpenAI. tabby

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tabby-ai-code-assi-1)

## About

For a self-hosted coding assistant connected to external model APIs, use [Tabby AI Code Assistant on Railway](https://railway.com/deploy/tabby-ai-code-assistant). This template generates Tabby's `config.toml` from Railway variables and keeps accounts, repository indexes and settings on a `/data` volume. Configure the completion, chat and embedding provider settings described below. Hosting the application yourself does not make external model calls local; review what code or context is sent to your provider.

This deployment is optimized for Railway's infrastructure, utilizing a **Dynamic Configuration Injection** method. Unlike standard setups, this template uses a custom Bash entrypoint to bridge Railway's environment variables with Tabby's `config.toml`.

It mounts a persistent **Railway Volume at `/data`**, ensuring that your user accounts, indexed repositories, and settings survive redeployments. Model inference is delegated to configured external APIs. Resource use and latency depend on your workload and provider. The template generates a JWT signing secret; review user registration and access controls before connecting sensitive repositories.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tabby | `tabbyml/tabby:20260119` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port on which the Tabby web server listens for incoming traffic. |
| `TABBY_MODEL` | gpt-4o-mini | The OpenAI model ID used for code completion and chat functions. |
| `OPENAI_API_KEY` | (secret) | Your secret OpenAI API key required for model authentication. |
| `TABBY_ENDPOINT` | https://api.openai.com/v1 | The base URL for the OpenAI-compatible API endpoint. |
| `TABBY_WEBSERVER_JWT_TOKEN_SECRET` | (secret) | A unique UUID used to sign and secure JWT authentication tokens. |

## Configuration

- **Start command:** `/bin/bash -c "export TABBY_ROOT=/data && printf '[model.completion.http]\\nkind = \"openai/completion\"\\nmodel_name = \"%s\"\\napi_key = \"%s\"\\napi_endpoint = \"%s\"\\n\\n[model.chat.http]\\nkind = \"openai/chat\"\\nmodel_name = \"%s\"\\napi_key = \"%s\"\\napi_endpoint = \"%s\"\\n\\n[model.embedding.http]\\nkind = \"openai/embedding\"\\nmodel_name = \"text-embedding-3-small\"\\napi_key = \"%s\"\\napi_endpoint = \"%s\"\\n' \"$TABBY_MODEL\" \"$OPENAI_API_KEY\" \"$TABBY_ENDPOINT\" \"$TABBY_MODEL\" \"$OPENAI_API_KEY\" \"$TABBY_ENDPOINT\" \"$OPENAI_API_KEY\" \"$TABBY_ENDPOINT\" > /data/config.toml && /opt/tabby/bin/tabby serve --device cpu --host 0.0.0.0 --port $PORT"`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/tabby-ai-code-assi-1)
