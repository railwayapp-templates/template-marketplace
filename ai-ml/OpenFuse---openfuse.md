# Deploy OpenFuse on Railway

CopilotKit's personal AI agent with its own browser, always on.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/openfuse)

## About

Run [OpenFuse](https://github.com/CopilotKit/openfuse), CopilotKit's open-source personal agent, on Railway. It has its own browser, files and tasks, and it stays on, so you can hand it work from your phone and come back to the results.

OpenFuse is a personal AI agent with a chat app, a private Chromium browser it can read pages and take screenshots with (and that you can take control of), saved documents, and background tasks that keep running after you close the app. Every email send or calendar change waits for your review.

This template deploys three services, the same layout as OpenFuse's own Render blueprint:

| Service | What it runs | Public? |
| --- | --- | --- |
| `openfuse-api` | The Hono API and the task worker, with a volume for the database, files and keys. | Yes (the web app calls it) |
| `openfuse-web` | The Expo web app, served as static files. | Yes (open this one) |
| `openfuse-browser` | Playwright and Chromium for page reads, screenshots and **Take control**. | No, private network only |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| openfuse-browser | [ashutoshanand13/openfuse-railway](https://github.com/ashutoshanand13/openfuse-railway) | Database |
| openfuse-api | [ashutoshanand13/openfuse-railway](https://github.com/ashutoshanand13/openfuse-railway) | Web service |
| openfuse-web | [ashutoshanand13/openfuse-railway](https://github.com/ashutoshanand13/openfuse-railway) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `WORKER_TOKEN` | openfuse-browser | (secret) | Shared secret the API uses to call this private browser. Generated at deploy; the API reads it by reference. |
| `PORT` | openfuse-api | 8787 | Port the API listens on. Keep 8787 (matches public networking). |
| `MODEL` | openfuse-api | openai/gpt-5 | Model as provider/model-id. Default openai/gpt-5; for Anthropic or Google, change it and add that provider key. |
| `WORKER_TOKEN` | openfuse-api | (secret) | Reads the private browser token by reference. Leave as is. |
| `OPENAI_API_KEY` | openfuse-api | (secret) | Your OpenAI API key for the default model. Stays on the server. |
| `PUBLIC_API_URL` | openfuse-api | - | Public HTTPS address of this API. Set for you. |
| `ALLOWED_ORIGINS` | openfuse-api | - | The web app address allowed to call this API (CORS). Set for you. |
| `CPK_TELEMETRY_ID` | openfuse-api | - | Optional. The CPK_TELEMETRY_ID from the same .env file. |
| `BROWSER_WORKER_URL` | openfuse-api | - | Private address of the browser service. Set for you. |
| `OPENFUSE_ACCESS_KEY` | openfuse-api | - | Your sign-in key for the web app, generated at deploy. Copy it from here. |
| `CPK_INTELLIGENCE_API_KEY` | openfuse-api | (secret) | Free CopilotKit Intelligence project key, required. Run npx copilotkit@latest login, then npx copilotkit@latest project select, and copy it from the .env file it writes. |
| `PORT` | openfuse-web | 8080 | Port Caddy serves the web app on. Keep 8080 (matches public networking). |
| `EXPO_PUBLIC_API_URL` | openfuse-web | - | The API address baked into the web app at build time. Set for you; redeploy this service if the API domain changes. |

## Configuration

- **Volume:** `/data`
- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS
- **Healthcheck:** `/`

**Category:** AI/ML · **Languages:** Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/openfuse)
