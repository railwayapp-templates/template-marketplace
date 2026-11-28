# Deploy OpenCode on Railway

Self-hosted lightweight open-source AI coding agent with web UI

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/opencode-railway-template)

## About

OpenCode is a lightweight and fast open-source AI coding agent designed to help developers write, debug, refactor, and understand code. It supports multiple AI providers and models while offering a powerful terminal experience and web interface. Deploy OpenCode on Railway to access your own AI-powered coding environment with persistent storage.

![opencode](https://raw.githubusercontent.com/anomalyco/opencode/dev/services/site/public/v1/docs/assets/lander/screenshot.png)

Hosting OpenCode on Railway provides a convenient way to run your own AI coding agent in the cloud without managing servers or installing development tools locally.

With this template, you can access OpenCode through a web browser, connect your preferred AI provider, and work on projects from a persistent cloud workspace.

OpenCode supports multiple AI models, making it easy to choose the provider that best fits your workflow and budget. Whether you're developing applications, debugging issues, or exploring unfamiliar codebases, OpenCode provides an extensible AI-powered development environment accessible from anywhere.

### Getting Started

Once your OpenCode deployment is complete:

1. **Open OpenCode:** Navigate to your Railway deployment and click the generated public domain.
2. **Authenticate:** Sign in using the username `opencode` and the password available in your Railway service variables.
3. **Connect an AI Provider:** Follow the OpenCode provider connection flow to connect a supported provider such as OpenAI, Anthropic, Google, or OpenRouter.
4. **Select a Model:** Choose your preferred available AI model.
5. **Start Coding:** Open or create a project in your workspace and start a new coding session.
6. **Work with AI:** Ask OpenCode to generate code, investigate bugs, explain files, refactor functions, or implement features.

**Example Prompts:**

- `Create a REST API using FastAPI with JWT authentication.`
- `Analyze this project and suggest performance improvements.`
- `Find potential bugs and security vulnerabilities in this codebase.`
- `Refactor this code to improve readability and maintainability.`

Your workspace and application data can persist across deployments through Railway's persistent storage. Store projects within the persistent workspace to avoid losing files during redeployments.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| opencode | `ghcr.io/anomalyco/opencode:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `HOME` | /data | Persistent home directory for OpenCode configuration and data |
| `PORT` | 4096 | HTTP server port |
| `OPENCODE_PASSWORD` | (secret) | Server authentication password for OpenCode v2 |
| `OPENCODE_SERVER_PASSWORD` | (secret) | Compatibility with older OpenCode versions |

## Configuration

- **Start command:** `/bin/sh -c 'mkdir -p /data/workspace && cd /data/workspace && exec opencode serve --hostname 0.0.0.0 --port 4096'`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/opencode-railway-template)
