# Deploy NextChat on Railway

Chat with any AI model from one self-hosted interface.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nextchat-ai)

## About

NextChat is a lightweight, open-source AI chat interface that lets users interact with large language models through a fast, responsive web application. It supports multiple AI providers, custom prompts, streaming responses, Markdown rendering, and browser-based conversation storage. NextChat provides a simple, self-hosted alternative to conventional AI chat applications.

Hosting NextChat on Railway provides a straightforward way to run your own AI chat interface without managing servers or complex infrastructure. This template deploys NextChat using its official Docker image, with Railway handling container execution, networking, HTTPS, and application availability.

NextChat runs as a single service on port `3000`, without requiring a dedicated database or persistent volume. Conversation history is stored locally in the user's browser, while AI requests are processed through configured model providers.

The deployment is suitable for personal use, development, and lightweight shared environments. External AI provider usage may incur additional costs.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nextchat | `yidadaa/chatgpt-next-web:latest` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `CODE` | - | Access password (recommended) |
| `PORT` | 3000 | Port |
| `BASE_URL` | - | Custom OpenAI-compatible API URL (optional) |
| `ENABLE_MCP` | false | Enable MCP support (optional) |
| `CUSTOM_MODELS` | - | Custom model list (optional) |
| `DEFAULT_MODEL` | - | Default AI model (optional) |
| `GOOGLE_API_KEY` | (secret) | Google Gemini API key (optional) |
| `OPENAI_API_KEY` | (secret) | OpenAI API key (optional if using other providers) |
| `DEEPSEEK_API_KEY` | (secret) | DeepSeek API key (optional) |
| `HIDE_USER_API_KEY` | (secret) | Hide custom API key input (optional) |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/nextchat-ai)
