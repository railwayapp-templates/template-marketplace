# Deploy Hugging Face Chat UI + MongoDB (Password Protected) on Railway

Open source HuggingChat interface with MongoDB behind a password gateway

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/hugging-face-chat-ui-mongodb-password-pr)

## About

Chat UI is the open source app that powers HuggingChat. It is a fast SvelteKit chat interface for any OpenAI-compatible API, with conversation history, file attachments, shareable conversations and MCP tool support. Bring a Hugging Face token, an OpenAI key, or point it at your own LiteLLM or Ollama endpoint.

Hosting Chat UI means running the app next to MongoDB, which stores conversations, settings, sessions and uploaded files. This template uses the official `ghcr.io/huggingface/chat-ui` image pinned to a fixed build, a dedicated MongoDB service with its own volume and generated credentials, and a small Caddy gateway.

The gateway matters: Chat UI has no login of its own unless you connect an OpenID Connect provider, so an exposed instance lets anyone chat on your API key. Here the Chat UI service has no public domain. The gateway is the only public service, asks for a generated username and password, and streams model responses through without buffering.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MongoDB | `mongo:8.0.34` | Database |
| chat-ui-gateway | `caddy:2.11-alpine` | Web service |
| Chat UI | `ghcr.io/huggingface/chat-ui:sha-90b4c86` | Worker |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `MONGO_URL` | MongoDB | - | Private network connection string (includes the port) that the Chat UI service references. |
| `MONGO_INITDB_ROOT_PASSWORD` | MongoDB | (secret) | Generated root password. It is applied on first boot only: changing it later does not change the password stored in the database. |
| `MONGO_INITDB_ROOT_USERNAME` | MongoDB | (secret) | Root user, created on first boot only. Setting it also turns on MongoDB authentication. |
| `PORT` | chat-ui-gateway | 8080 | Port the gateway listens on. Railway's healthcheck probes it. |
| `UPSTREAM` | chat-ui-gateway | - | Private address and port of the Chat UI service. |
| `UI_PASSWORD` | chat-ui-gateway | (secret) | Password for the browser login prompt. Generated on deploy. Change it here at any time and the gateway redeploys with the new value. |
| `UI_USERNAME` | chat-ui-gateway | (secret) | Username for the browser login prompt in front of Chat UI. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | chat-ui-gateway | true | Lets the Alpine based Caddy image resolve Railway private network names. |
| `HOST` | Chat UI | :: | Bind address read by server.js (default 0.0.0.0). :: makes Node listen on IPv6 and IPv4, so both the Railway healthcheck (IPv4) and the gateway over the private network (IPv6) connect. |
| `PORT` | Chat UI | 3000 | Chat UI listen port (server.js reads PORT, default 3000). Railway's healthcheck probes $PORT and the gateway proxies to it, so keep it at 3000. |
| `MODELS` | Chat UI | - | JSON5 array of per model overrides (name, multimodal, supportsTools, parameters). Each id must match an id from the model list. Not needed for a normal setup. |
| `TASK_MODEL` | Chat UI | - | Model id from the OPENAI_BASE_URL model list used for conversation titles. Blank uses the conversation's own model. |
| `MCP_SERVERS` | Chat UI | - | JSON array of MCP servers offered to every user, for example [{"name":"Hugging Face","url":"https://hf.co/mcp"}]. |
| `MONGODB_URL` | Chat UI | - | MongoDB connection string over the private network. Conversations, settings, sessions and uploaded files (GridFS) all live in MongoDB. The app exits at boot if it cannot connect. |
| `ALLOW_IFRAME` | Chat UI | false | false blocks other sites from embedding the app in an iframe. Upstream default is true. |
| `OPENID_SCOPES` | Chat UI | - | Scopes requested at login. The upstream default contains Hugging Face only scopes, so set this to openid profile email for any other provider. |
| `PUBLIC_ORIGIN` | Chat UI | - | Public URL of the gateway, with no trailing slash and no path. Used for share links, the OIDC and MCP OAuth redirect URLs. Change it if you attach a custom domain to the gateway. |
| `OPENAI_API_KEY` | Chat UI | (secret) | API key for OPENAI_BASE_URL. For the default Hugging Face router this is a Hugging Face access token with the Inference Providers permission. The app boots without it and lists models, but every chat message fails until it is set. |
| `ADMIN_CLI_LOGIN` | Chat UI | (secret) | false stops the app from printing a one time admin login link into the deploy logs. Set to true only if you need the admin session. |
| `MONGODB_DB_NAME` | Chat UI | chat-ui | Database name inside MongoDB. |
| `OPENAI_BASE_URL` | Chat UI | https://router.huggingface.co/v1 | OpenAI-compatible base URL. The model list is fetched once at boot from this URL plus /models, and the app exits if that request fails. The Hugging Face router answers /models without a key. For OpenAI use https://api.openai.com/v1 and set OPENAI_API_KEY in the same change. |
| `PUBLIC_APP_NAME` | Chat UI | ChatUI | Name shown as the title across the app. |
| `OPENID_CLIENT_ID` | Chat UI | - | Enables per user login through an OpenID Connect provider. Leave blank to keep anonymous browser sessions behind the gateway password. Redirect URI to register: PUBLIC_ORIGIN plus /login/callback. |
| `OPENID_PROVIDER_URL` | Chat UI | - | OpenID Connect issuer URL. Blank means https://huggingface.co. For Google use https://accounts.google.com. |
| `OPENID_CLIENT_SECRET` | Chat UI | (secret) | Client secret for the OpenID Connect provider. |
| `MCP_OAUTH_ENCRYPTION_KEY` | Chat UI | - | Encrypts MCP server OAuth tokens at rest in MongoDB. Generated once. Rotating it forces users to reconnect their MCP servers. |

## Configuration

- **Start command:** `docker-entrypoint.sh mongod --ipv6 --bind_ip_all --wiredTigerCacheSizeGB 0.25 --setParameter diagnosticDataCollectionEnabled=false`
- **Volume:** `/data/db`
- **Start command:** `sh -c 'echo IyBTdGFydCBjb21tYW5kIG9mIHRoZSBjaGF0LXVpLWdhdGV3YXkgc2VydmljZSAoY2FkZHk6Mi4xMS1hbHBpbmUpLgojIEVtYmVkZGVkIGFzIGJhc2U2NCBpbiBzZXJpYWxpemVkLWNvbmZpZy5qc29uOyByZWdlbmVyYXRlIHdpdGg6CiMgICBiYXNlNjQgPCBzY3JpcHRzL2dhdGV3YXktc3RhcnQuc2ggfCB0ciAtZCAnXG4nCiMgQmFzaWMgYXV0aCBpbiBmcm9udCBvZiB0aGUgcHJpdmF0ZSBDaGF0IFVJIHNlcnZpY2UuIGJjcnlwdCBjb3N0IDEwIGtlZXBzIHRoZQojIHBlciByZXF1ZXN0IGNoZWNrIGNoZWFwICh0aGUgcGFzc3dvcmQgaXMgYSBnZW5lcmF0ZWQgMjQgY2hhcmFjdGVyIHNlY3JldCkuCnNldCAtZQo6ICIke1BPUlQ6P1BPUlQgaXMgcmVxdWlyZWR9Igo6ICIke1VJX1VTRVJOQU1FOj9VSV9VU0VSTkFNRSBpcyByZXF1aXJlZH0iCjogIiR7VUlfUEFTU1dPUkQ6P1VJX1BBU1NXT1JEIGlzIHJlcXVpcmVkfSIKOiAiJHtVUFNUUkVBTTo/VVBTVFJFQU0gaXMgcmVxdWlyZWR9IgpIQVNIPSIkKGNhZGR5IGhhc2gtcGFzc3dvcmQgLS1hbGdvcml0aG0gYmNyeXB0IC0tYmNyeXB0LWNvc3QgMTAgLS1wbGFpbnRleHQgIiRVSV9QQVNTV09SRCIpIgpwcmludGYgJyVzXG4nIFwKICAneycgXAogICcgIGF1dG9faHR0cHMgb2ZmJyBcCiAgJyAgYWRtaW4gb2ZmJyBcCiAgJyAgc2VydmVycyB7JyBcCiAgJyAgICBwcm90b2NvbHMgaDEgaDJjJyBcCiAgJyAgfScgXAogICd9JyBcCiAgIjokUE9SVCB7IiBcCiAgJyAgaGFuZGxlIC9nYXRld2F5LWhlYWx0aCB7JyBcCiAgJyAgICByZXNwb25kICJvayIgMjAwJyBcCiAgJyAgfScgXAogICcgIGhhbmRsZSB7JyBcCiAgJyAgICBiYXNpY19hdXRoIHsnIFwKICAiICAgICAgJFVJX1VTRVJOQU1FICRIQVNIIiBcCiAgJyAgICB9JyBcCiAgIiAgICByZXZlcnNlX3Byb3h5ICRVUFNUUkVBTSB7IiBcCiAgJyAgICAgIGZsdXNoX2ludGVydmFsIC0xJyBcCiAgJyAgICAgIGhlYWRlcl91cCAtQXV0aG9yaXphdGlvbicgXAogICcgICAgfScgXAogICcgIH0nIFwKICAnfScgPiAvZXRjL2NhZGR5L0NhZGR5ZmlsZQpleGVjIGNhZGR5IHJ1biAtLWNvbmZpZyAvZXRjL2NhZGR5L0NhZGR5ZmlsZSAtLWFkYXB0ZXIgY2FkZHlmaWxlCg== | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/healthcheck`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/hugging-face-chat-ui-mongodb-password-pr)
