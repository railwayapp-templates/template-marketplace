# Deploy EmpirioLabs AI Agent on Railway

An AI agent for EmpirioLabs AI models and tools, built with Next.js.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/empiriolabs-ai-agent)

## About

EmpirioLabs AI Agent is an open-source AI agent for EmpirioLabs AI. Chat with any text model in the live EmpirioLabs AI catalog, and let the agent use EmpirioLabs AI tools: generate images, video, 3D assets, speech and music, transcribe audio, read documents, search the web and more. It is built with Next.js, the AI SDK and MCP.

The template deploys one Next.js service from the EmpirioLabs-AI/empiriolabs-agent repository. Railway builds the app, checks `/api/health` before each deployment goes live, and gives it a public domain. Leave `EMPIRIOLABS_API_KEY` empty, and each visitor signs in with their own EmpirioLabs AI account or continues with their own API key, so their chats and tool calls use their own credits. Set `EMPIRIOLABS_API_KEY` to use one key for every visitor, for a private deployment; the app reads it only on the server. The tools come from the live tool list of the EmpirioLabs AI MCP server, so new tools appear without a code change. `EMPIRIOLABS_MODEL` sets the model the chat starts with.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| empiriolabs-agent | [EmpirioLabs-AI/empiriolabs-agent](https://github.com/EmpirioLabs-AI/empiriolabs-agent) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | The port the app listens on. The public domain routes to it. |
| `APP_URL` | - | The public address of the app, used for sign-in. Railway sets it from the service domain. |
| `EMPIRIOLABS_MODEL` | - | Optional. The model ID or alias the chat starts with, for example glm-5-3-flash. Without it, the chat starts with the first featured chat model. |
| `EMPIRIOLABS_API_KEY` | (secret) | Optional. Leave it empty, and each visitor signs in with their own EmpirioLabs AI account. Set an API key from https://platform.empiriolabs.ai/dashboard/api-keys to use one key for every visitor, for a private deployment. |
| `RAILPACK_NODE_NPM_INSTALL` | npm ci --ignore-scripts | Installs dependencies from the lockfile with install scripts turned off. |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/empiriolabs-ai-agent)
