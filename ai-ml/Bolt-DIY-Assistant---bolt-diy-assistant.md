# Deploy Bolt DIY Assistant on Railway

Bolt.diy, open-source AI app builder with preview & multi-model support.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/bolt-diy-assistant)

## About

Bolt.diy is an open-source AI-powered application builder that enables developers to create, edit, and preview full-stack applications directly from their browser. It supports multiple AI providers and models, allowing users to build applications through natural language prompts. Deploy Bolt.diy on Railway to access your own self-hosted AI development environment.

Hosting Bolt.diy on Railway provides a convenient way to run an AI-powered development platform without managing servers or complex infrastructure.

This template deploys Bolt.diy with a browser-based development interface, password-protected access, and support for multiple AI model providers.

Bolt.diy uses WebContainers technology to execute development environments directly in the browser, enabling live previews, package installation, and interactive development workflows.

With Railway handling deployment and infrastructure, developers can focus on building applications, generating code, and experimenting with different AI models from a single interface.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| caddy | `caddy:2-alpine` | Web service |
| boltdiy | `ghcr.io/stackblitz-labs/bolt.diy:latest` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | caddy | 8080 | Public HTTP gateway port |
| `BOLT_UPSTREAM` | caddy | - | Bolt.diy private endpoint |
| `BOLT_AUTH_PASSWORD` | caddy | (secret) | Auto-generated gateway password |
| `BOLT_AUTH_USERNAME` | caddy | (secret) | Basic Authentication username |
| `HOST` | boltdiy | 0.0.0.0 | Bind the application to all network interfaces |
| `PORT` | boltdiy | 5173 | HTTP server port |
| `NODE_ENV` | boltdiy | production | Run Bolt.diy in production mode |
| `RUNNING_IN_DOCKER` | boltdiy | true | Enable Docker runtime configuration |

## Configuration

- **Start command:** ` /bin/sh -ec 'HASH=$(caddy hash-password --plaintext "$BOLT_AUTH_PASSWORD"); printf ":%s {\n basic_auth {\n %s %s\n }\n reverse_proxy %s {\n  header_up Host localhost\n }\n}\n" "$PORT" "$BOLT_AUTH_USERNAME" "$HASH" "$BOLT_UPSTREAM" > /tmp/Caddyfile; exec caddy run --config /tmp/Caddyfile --adapter caddyfile'`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/bolt-diy-assistant)
