# Deploy Wiro AI Next.js Starter on Railway

Run 1,000+ Wiro AI models in Next.js: playground, image, video, audio, chat

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/wiro-ai-nextjs-starter)

## About

Wiro AI Next.js Starter is an open-source Next.js app for the Wiro AI API: a Playground for any of the 1,000+ models, image, video and audio tools, a streaming LLM chat built with the Vercel AI SDK, and a history of your runs. Route handlers make every call to Wiro AI, so the API key stays on the server.

The app is a standard Next.js 16 server. Railway builds it with Railpack, which runs `npm install` and `npm run build`, then starts it with `npm run start` on the port Railway assigns. The server needs one variable, `WIRO_API_KEY`, and makes outbound HTTPS calls to `api.wiro.ai` and `llm.wiro.ai`. It keeps no database and no files: generated images and videos are served from the Wiro AI CDN.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Wiro-Next-Starter | [wiroai/Wiro-Next-Starter](https://github.com/wiroai/Wiro-Next-Starter) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port the app listens on. The public domain points to it, so leave it at 8080. |
| `WIRO_API_KEY` | (secret) | API key of your Wiro AI project. Create a project at https://wiro.ai/panel/project/new |
| `MAX_RUN_PRICE` | - | Optional. The most one run may cost, in USD, such as 0.10. Runs that cost more are refused. |
| `MAX_UPLOAD_MB` | - | Optional. The largest file the upload route takes, in MB. 25 when empty. |
| `WIRO_API_SECRET` | (secret) | API secret, only for projects that use signature authentication. Leave empty for API Key Only projects. |
| `BASIC_AUTH_PASSWORD` | (secret) | Optional. When set, the app asks for this password before any page opens. Any user name works. |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/wiro-ai-nextjs-starter)
