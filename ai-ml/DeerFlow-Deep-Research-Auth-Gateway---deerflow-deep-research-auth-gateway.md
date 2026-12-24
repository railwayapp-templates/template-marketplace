# Deploy DeerFlow Deep Research + Auth Gateway on Railway

ByteDance deep research agent, pinned v2.2.0, password gateway + Postgres

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/deerflow-deep-research-auth-gateway)

## About

DeerFlow is ByteDance's open source super agent harness for deep research, report writing and coding tasks. A lead agent plans the work, spins up sub agents, searches and reads the web, writes files and keeps long term memory, all from a chat style web UI with threads, projects, skills and MCP tools.

This template runs the official `ghcr.io/bytedance/deer-flow-backend:v2.2.0` and `ghcr.io/bytedance/deer-flow-frontend:v2.2.0` images, pinned to the v2.2.0 release, with no forks or custom builds. A Caddy gateway is the only public service: it asks for a username and password before anything else loads, then routes `/api` to the DeerFlow API and every other path to the web UI, exactly like upstream nginx. That matters because a fresh DeerFlow lets the first visitor create the admin account, and the agent can write files and start MCP tools inside its container. Behind the gateway, DeerFlow's own login is on, self sign up is off, and Postgres stores users, threads, run history and checkpoints. A volume keeps thread files, memory and the encrypted model catalog.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| deerflow-api | `ghcr.io/bytedance/deer-flow-backend:v2.2.0` | Database |
| Postgres | `ghcr.io/railwayapp-templates/postgres-ssl:17` | Database |
| deerflow-web | `ghcr.io/bytedance/deer-flow-frontend:v2.2.0` | Worker |
| DeerFlow | `caddy:2.11-alpine` | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | deerflow-api | 8001 | API listen port (uvicorn). Railway probes $PORT for the /health check; the DeerFlow gateway service proxies to :8001. |
| `DATABASE_URL` | deerflow-api | - | Postgres over the private network. config.yaml references it as $DATABASE_URL for users, threads, run events and the LangGraph checkpointer; the asyncpg driver prefix is added by DeerFlow. |
| `JINA_API_KEY` | deerflow-api | (secret) | Optional. Raises the rate limit of the keyless Jina Reader used by the web_fetch tool. |
| `OPENAI_MODEL` | deerflow-api | gpt-5 | Model id used when OPENAI_API_KEY is set (for OpenRouter use its vendor/model id format). |
| `DEER_FLOW_ENV` | deerflow-api | production | Marks the deployment as production, which makes DeerFlow ignore DEER_FLOW_AUTH_DISABLED=1 so authentication can never be switched off by a stray variable. |
| `DEER_FLOW_HOME` | deerflow-api | /app/backend/.deer-flow | Runtime data directory on the volume: thread files and uploads, memory, custom agents, managed model catalog, the credentials encryption key and extensions_config.json. |
| `OPENAI_API_KEY` | deerflow-api | (secret) | Optional. When set, config.yaml registers one OpenAI compatible model named default from OPENAI_MODEL and OPENAI_BASE_URL. Leave empty to add models as the admin in Settings > Models instead (keys are stored encrypted on the volume). |
| `TAVILY_API_KEY` | deerflow-api | (secret) | Optional. Only used if you switch web_search to Tavily through DEER_FLOW_CONFIG_B64; the default search is keyless DuckDuckGo. |
| `AUTH_JWT_SECRET` | deerflow-api | (secret) | Signs DeerFlow login session cookies. Generated once; rotating it signs every user out. |
| `OPENAI_BASE_URL` | deerflow-api | https://api.openai.com/v1 | OpenAI compatible endpoint used when OPENAI_API_KEY is set. Point it at OpenRouter, DeepSeek, a LiteLLM proxy or any other OpenAI compatible API. |
| `AUTH_TRUSTED_PROXIES` | deerflow-api | - | Trust X-Real-IP only from the auth gateway, so the per IP login lockout counts real clients instead of locking everyone out together. |
| `DEER_FLOW_CONFIG_B64` | deerflow-api | - | Optional. A full DeerFlow config.yaml, base64 encoded. When set it replaces the generated config entirely (keep secrets as $VAR references; the Docker/AIO sandbox and provisioner are not available on Railway). |
| `GATEWAY_CORS_ORIGINS` | deerflow-api | - | Browser origin allowed to call the login, initialize and register endpoints (same origin check on top of the CSRF double submit cookie). |
| `DEER_FLOW_CONFIG_PATH` | deerflow-api | /app/backend/config.yaml | Where the start command writes config.yaml on every boot (generated from these variables, or decoded from DEER_FLOW_CONFIG_B64). |
| `DEER_FLOW_PROJECT_ROOT` | deerflow-api | /app | Project root used to resolve relative runtime paths, as in upstream docker-compose. |
| `DEER_FLOW_ALLOW_HOST_BASH` | deerflow-api | false | Lets the agent run shell commands directly inside this container (LocalSandboxProvider has no isolation). Leave false unless every user is fully trusted; file tools and web research work without it. |
| `DEER_FLOW_ALLOW_REGISTRATION` | deerflow-api | false | Self sign up for extra local accounts. Off: the first admin is created on the setup screen, and further users are added by the admin. Set true only if everyone who has the gateway password may create an account. |
| `DEER_FLOW_INTERNAL_AUTH_TOKEN` | deerflow-api | (secret) | Shared internal token DeerFlow uses for its own service to service calls (IM channels, scheduled runs). |
| `DEER_FLOW_EXTENSIONS_CONFIG_PATH` | deerflow-api | /app/backend/.deer-flow/extensions_config.json | MCP server and skill state. DeerFlow edits it at runtime, so it lives on the volume and is only seeded when missing. |
| `POSTGRES_DB` | Postgres | deerflow | Database name. |
| `DATABASE_URL` | Postgres | - | Private-network connection string (IPv6, includes port). |
| `POSTGRES_USER` | Postgres | (secret) | Database superuser. |
| `POSTGRES_PASSWORD` | Postgres | (secret) | Generated database password. |
| `DATABASE_PUBLIC_URL` | Postgres | - | Public URL via the TCP proxy (for psql / GUI clients). |
| `PORT` | deerflow-web | 3000 | Next.js listen port (next start reads PORT). Railway probes $PORT for the healthcheck; the DeerFlow gateway service proxies to :3000. |
| `NODE_ENV` | deerflow-web | production | Production mode for next start. |
| `BETTER_AUTH_SECRET` | deerflow-web | (secret) | Session secret upstream requires for the web UI in production (at least 32 characters). Generated once. |
| `NEXT_TELEMETRY_DISABLED` | deerflow-web | 1 | Turns off Next.js telemetry. |
| `DEER_FLOW_TRUSTED_ORIGINS` | deerflow-web | - | Public origin of this deployment (the auth gateway domain). |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | deerflow-web | true | Alpine image: makes *.railway.internal resolve over Railway private networking for the server side API calls. |
| `DEER_FLOW_INTERNAL_GATEWAY_BASE_URL` | deerflow-web | - | Private URL of the DeerFlow API for server side calls from the web UI (session checks during rendering). |
| `PORT` | DeerFlow | 8080 | Port the auth gateway listens on. Railway probes $PORT for the healthcheck, so keep it equal to the domain target port (8080). |
| `API_UPSTREAM` | DeerFlow | - | Private address of the DeerFlow API (FastAPI gateway). /api, /health, /docs and /openapi.json are routed here, and /api/langgraph/* is rewritten to /api/* exactly like upstream nginx. |
| `WEB_UPSTREAM` | DeerFlow | - | Private address of the DeerFlow web UI (Next.js). Every other path is routed here. |
| `BASIC_AUTH_PASSWORD` | DeerFlow | (secret) | Password for the browser login prompt. Generated on deploy; change it here at any time and redeploy this service. |
| `BASIC_AUTH_USERNAME` | DeerFlow | (secret) | Username for the browser login prompt in front of DeerFlow. This gateway is the only public service; nothing reaches DeerFlow without it. |
| `ENABLE_ALPINE_PRIVATE_NETWORKING` | DeerFlow | true | Alpine image: makes *.railway.internal resolve over Railway private networking. |

## Configuration

- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7REFUQUJBU0VfVVJMOj9EQVRBQkFTRV9VUkwgaXMgcmVxdWlyZWR9IgpIT01FX0RJUj0iJHtERUVSX0ZMT1dfSE9NRTotL2FwcC9iYWNrZW5kLy5kZWVyLWZsb3d9IgpDRkc9IiR7REVFUl9GTE9XX0NPTkZJR19QQVRIOi0vYXBwL2JhY2tlbmQvY29uZmlnLnlhbWx9IgpFWFQ9IiR7REVFUl9GTE9XX0VYVEVOU0lPTlNfQ09ORklHX1BBVEg6LSRIT01FX0RJUi9leHRlbnNpb25zX2NvbmZpZy5qc29ufSIKbWtkaXIgLXAgIiRIT01FX0RJUiIKIyBNQ1Agc2VydmVycyBhbmQgc2tpbGwgc3RhdGU6IHdyaXRhYmxlIGF0IHJ1bnRpbWUsIHNvIGl0IGxpdmVzIG9uIHRoZSB2b2x1bWUuIFNlZWQgb25jZS4KWyAtcyAiJEVYVCIgXSB8fCBwcmludGYgJyVzXG4nICd7Im1jcFNlcnZlcnMiOnt9LCJza2lsbHMiOnt9fScgPiAiJEVYVCIKaWYgWyAtbiAiJERFRVJfRkxPV19DT05GSUdfQjY0IiBdOyB0aGVuCiAgZWNobyAiZGVlcmZsb3ctc3RhcnQ6IGNvbmZpZy55YW1sIHRha2VuIGZyb20gREVFUl9GTE9XX0NPTkZJR19CNjQiCiAgcHJpbnRmICclcycgIiRERUVSX0ZMT1dfQ09ORklHX0I2NCIgfCBiYXNlNjQgLWQgPiAiJENGRyIKZWxzZQogIGlmIFsgLW4gIiRPUEVOQUlfQVBJX0tFWSIgXTsgdGhlbgogICAgOiAiJHtPUEVOQUlfTU9ERUw6P09QRU5BSV9NT0RFTCBpcyByZXF1aXJlZCB3aGVuIE9QRU5BSV9BUElfS0VZIGlzIHNldH0iCiAgICA6ICIke09QRU5BSV9CQVNFX1VSTDo/T1BFTkFJX0JBU0VfVVJMIGlzIHJlcXVpcmVkIHdoZW4gT1BFTkFJX0FQSV9LRVkgaXMgc2V0fSIKICAgIE1PREVMUz0nbW9kZWxzOgogIC0gbmFtZTogZGVmYXVsdAogICAgZGlzcGxheV9uYW1lOiBEZWZhdWx0IG1vZGVsCiAgICB1c2U6IGxhbmdjaGFpbl9vcGVuYWk6Q2hhdE9wZW5BSQogICAgbW9kZWw6ICRPUEVOQUlfTU9ERUwKICAgIGFwaV9rZXk6ICRPUEVOQUlfQVBJX0tFWQogICAgYmFzZV91cmw6ICRPUEVOQUlfQkFTRV9VUkwKICAgIHJlcXVlc3RfdGltZW91dDogNjAwLjAKICAgIG1heF9yZXRyaWVzOiAyJwogICAgTUVNT1JZX0VOQUJMRUQ9dHJ1ZQogICAgTUVNT1JZX01BTkFHRVI9ZGVlcm1lbQogICAgZWNobyAiZGVlcmZsb3ctc3RhcnQ6IE9QRU5BSV9BUElfS0VZIHNldCwgcmVnaXN0ZXJpbmcgbW9kZWwgZnJvbSBPUEVOQUlfTU9ERUwiCiAgZWxzZQogICAgTU9ERUxTPSdtb2RlbHM6IFtdJwogICAgIyBEZWVyTWVtIGV4dHJhY3Rpb24gbmVlZHMgYSBjb25maWcgbW9kZWw7IHdpdGhvdXQgb25lIHVwc3RyZWFtIGxvZ3MgYSB0cmFjZWJhY2sgYW5kIGRpc2FibGVzIGl0IGFueXdheS4KICAgIE1FTU9SWV9FTkFCTEVEPWZhbHNlCiAgICBNRU1PUllfTUFOQUdFUj1ub29wCiAgICBlY2hvICJkZWVyZmxvdy1zdGFydDogbm8gT1BFTkFJX0FQSV9LRVksIHN0YXJ0aW5nIHdpdGggbm8gY29uZmlnIG1vZGVscyAoYWRkIG9uZSBpbiBTZXR0aW5ncyA+IE1vZGVscyBhcyB0aGUgYWRtaW4pIgogIGZpCiAgY2F0ID4gIiRDRkciIDw8RU9GCmNvbmZpZ192ZXJzaW9uOiA2Mwpsb2dfbGV2ZWw6ICR7REVFUl9GTE9XX0xPR19MRVZFTDotaW5mb30KJE1PREVMUwp0b29sX2dyb3VwczoKICAtIG5hbWU6IHdlYgogIC0gbmFtZTogZmlsZTpyZWFkCiAgLSBuYW1lOiBmaWxlOndyaXRlCiAgLSBuYW1lOiBiYXNoCnRvb2xzOgogIC0gbmFtZTogd2ViX3NlYXJjaAogICAgZ3JvdXA6IHdlYgogICAgdXNlOiBkZWVyZmxvdy5jb21tdW5pdHkuZGRnX3NlYXJjaC50b29sczp3ZWJfc2VhcmNoX3Rvb2wKICAgIG1heF9yZXN1bHRzOiA1CiAgLSBuYW1lOiB3ZWJfZmV0Y2gKICAgIGdyb3VwOiB3ZWIKICAgIHVzZTogZGVlcmZsb3cuY29tbXVuaXR5LmppbmFfYWkudG9vbHM6d2ViX2ZldGNoX3Rvb2wKICAgIHRpbWVvdXQ6IDEwCiAgLSBuYW1lOiBscwogICAgZ3JvdXA6IGZpbGU6cmVhZAogICAgdXNlOiBkZWVyZmxvdy5zYW5kYm94LnRvb2xzOmxzX3Rvb2wKICAtIG5hbWU6IHJlYWRfZmlsZQogICAgZ3JvdXA6IGZpbGU6cmVhZAogICAgdXNlOiBkZWVyZmxvdy5zYW5kYm94LnRvb2xzOnJlYWRfZmlsZV90b29sCiAgLSBuYW1lOiBnbG9iCiAgICBncm91cDogZmlsZTpyZWFkCiAgICB1c2U6IGRlZXJmbG93LnNhbmRib3gudG9vbHM6Z2xvYl90b29sCiAgICBtYXhfcmVzdWx0czogMjAwCiAgLSBuYW1lOiBncmVwCiAgICBncm91cDogZmlsZTpyZWFkCiAgICB1c2U6IGRlZXJmbG93LnNhbmRib3gudG9vbHM6Z3JlcF90b29sCiAgICBtYXhfcmVzdWx0czogMTAwCiAgLSBuYW1lOiB3cml0ZV9maWxlCiAgICBncm91cDogZmlsZTp3cml0ZQogICAgdXNlOiBkZWVyZmxvdy5zYW5kYm94LnRvb2xzOndyaXRlX2ZpbGVfdG9vbAogIC0gbmFtZTogc3RyX3JlcGxhY2UKICAgIGdyb3VwOiBmaWxlOndyaXRlCiAgICB1c2U6IGRlZXJmbG93LnNhbmRib3gudG9vbHM6c3RyX3JlcGxhY2VfdG9vbAogIC0gbmFtZTogYmFzaAogICAgZ3JvdXA6IGJhc2gKICAgIHVzZTogZGVlcmZsb3cuc2FuZGJveC50b29sczpiYXNoX3Rvb2wKc2FuZGJveDoKICB1c2U6IGRlZXJmbG93LnNhbmRib3gubG9jYWw6TG9jYWxTYW5kYm94UHJvdmlkZXIKICBhbGxvd19ob3N0X2Jhc2g6ICR7REVFUl9GTE9XX0FMTE9XX0hPU1RfQkFTSDotZmFsc2V9CmRhdGFiYXNlOgogIGJhY2tlbmQ6IHBvc3RncmVzCiAgcG9zdGdyZXNfdXJsOiBcJERBVEFCQVNFX1VSTApjaGVja3BvaW50ZXI6CiAgdHlwZTogcG9zdGdyZXMKICBjb25uZWN0aW9uX3N0cmluZzogXCREQVRBQkFTRV9VUkwKcnVuX2V2ZW50czoKICBiYWNrZW5kOiBkYgptZW1vcnk6CiAgZW5hYmxlZDogJHtERUVSX0ZMT1dfTUVNT1JZX0VOQUJMRUQ6LSRNRU1PUllfRU5BQkxFRH0KICBtYW5hZ2VyX2NsYXNzOiAke0RFRVJfRkxPV19NRU1PUllfTUFOQUdFUjotJE1FTU9SWV9NQU5BR0VSfQphdXRoOgogIGxvY2FsOgogICAgYWxsb3dfcmVnaXN0cmF0aW9uOiAke0RFRVJfRkxPV19BTExPV19SRUdJU1RSQVRJT046LWZhbHNlfQpFT0YKZmkKY2QgL2FwcC9iYWNrZW5kClBZVEhPTlBBVEg9LiBleGVjIHV2IHJ1biAtLW5vLXN5bmMgdXZpY29ybiBhcHAuZ2F0ZXdheS5hcHA6YXBwIC0taG9zdCAwLjAuMC4wIC0tcG9ydCAiJFBPUlQiIC0td29ya2VycyAxIC0tdGltZW91dC1ncmFjZWZ1bC1zaHV0ZG93biAxMAo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/health`
- **Volume:** `/app/backend/.deer-flow`
- **TCP Proxies:** 5432
- **Volume:** `/var/lib/postgresql/data`
- **Healthcheck:** `/`
- **Start command:** `sh -c 'echo c2V0IC1lCjogIiR7UE9SVDo/UE9SVCBpcyByZXF1aXJlZH0iCjogIiR7QkFTSUNfQVVUSF9VU0VSTkFNRTo/QkFTSUNfQVVUSF9VU0VSTkFNRSBpcyByZXF1aXJlZH0iCjogIiR7QkFTSUNfQVVUSF9QQVNTV09SRDo/QkFTSUNfQVVUSF9QQVNTV09SRCBpcyByZXF1aXJlZH0iCjogIiR7QVBJX1VQU1RSRUFNOj9BUElfVVBTVFJFQU0gaXMgcmVxdWlyZWR9Igo6ICIke1dFQl9VUFNUUkVBTTo/V0VCX1VQU1RSRUFNIGlzIHJlcXVpcmVkfSIKSEFTSD0iJChjYWRkeSBoYXNoLXBhc3N3b3JkIC0tcGxhaW50ZXh0ICIkQkFTSUNfQVVUSF9QQVNTV09SRCIpIgpjYXQgPiAvZXRjL2NhZGR5L0NhZGR5ZmlsZSA8PEVPRgp7CglhdXRvX2h0dHBzIG9mZgoJYWRtaW4gb2ZmCglzZXJ2ZXJzIHsKCQl0cnVzdGVkX3Byb3hpZXMgc3RhdGljIHByaXZhdGVfcmFuZ2VzIDEwMC42NC4wLjAvMTAKCQlwcm90b2NvbHMgaDEgaDJjCgl9Cn0KOiR7UE9SVH0gewoJQGxhbmdncmFwaCBwYXRoIC9hcGkvbGFuZ2dyYXBoIC9hcGkvbGFuZ2dyYXBoLyoKCUBhcGkgcGF0aCAvYXBpIC9hcGkvKiAvaGVhbHRoIC9oZWFsdGgvKiAvZG9jcyAvZG9jcy8qIC9yZWRvYyAvcmVkb2MvKiAvb3BlbmFwaS5qc29uCglyb3V0ZSB7CgkJcmVzcG9uZCAvZ2F0ZXdheS1oZWFsdGggIm9rIiAyMDAKCQliYXNpY19hdXRoIHsKCQkJJHtCQVNJQ19BVVRIX1VTRVJOQU1FfSAke0hBU0h9CgkJfQoJCXJlcXVlc3RfaGVhZGVyIC1BdXRob3JpemF0aW9uCgkJcmVxdWVzdF9oZWFkZXIgWC1SZWFsLUlQIHtjbGllbnRfaXB9CgkJaGFuZGxlIEBsYW5nZ3JhcGggewoJCQl1cmkgcGF0aF9yZWdleHAgXi9hcGkvbGFuZ2dyYXBoIC9hcGkKCQkJcmV2ZXJzZV9wcm94eSAke0FQSV9VUFNUUkVBTX0gewoJCQkJZmx1c2hfaW50ZXJ2YWwgLTEKCQkJfQoJCX0KCQloYW5kbGUgQGFwaSB7CgkJCXJldmVyc2VfcHJveHkgJHtBUElfVVBTVFJFQU19IHsKCQkJCWZsdXNoX2ludGVydmFsIC0xCgkJCX0KCQl9CgkJaGFuZGxlIHsKCQkJcmV2ZXJzZV9wcm94eSAke1dFQl9VUFNUUkVBTX0gewoJCQkJZmx1c2hfaW50ZXJ2YWwgLTEKCQkJfQoJCX0KCX0KfQpFT0YKZXhlYyBjYWRkeSBydW4gLS1jb25maWcgL2V0Yy9jYWRkeS9DYWRkeWZpbGUgLS1hZGFwdGVyIGNhZGR5ZmlsZQo= | base64 -d > /tmp/start.sh && exec sh /tmp/start.sh'`
- **Healthcheck:** `/gateway-health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/deerflow-deep-research-auth-gateway)
