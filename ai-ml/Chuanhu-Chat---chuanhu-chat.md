# Deploy Chuanhu Chat on Railway

Password-protected web UI for ChatGPT and other LLM APIs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/chuanhu-chat)

## About

[Chuanhu Chat](https://github.com/GaiZhenbiao/ChuanhuChatGPT) (ChuanhuChatGPT) is a web UI for ChatGPT and many other LLM APIs: chat history, file-based Q&A, web search, prompt templates and model switching in one interface.

This template runs the official `tuchuanhuhuhu/chuanhuchatgpt:latest` image (Gradio UI on port 7860). The start command writes a `config.json` that turns on login, so the public URL is not open to strangers: sign in as `admin` with the password in the service's `CHUANHU_PASSWORD` variable (generated at deploy). To use the app, add an `OPENAI_API_KEY` variable (or `DEEPSEEK_API_KEY`, `GOOGLE_GENAI_API_KEY`, and so on) and redeploy, or paste a key in the UI settings after login.

Chat history is kept inside the container and resets on redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Chuanhu Chat | `tuchuanhuhuhu/chuanhuchatgpt:latest` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `CHUANHU_PASSWORD` | (secret) |

## Configuration

- **Start command:** `sh -c 'cd /app && printf "{\"users\": [[\"admin\", \"%s\"]], \"server_port\": 7860}" "$CHUANHU_PASSWORD" > config.json && exec python3 -u ChuanhuChatbot.py'`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/chuanhu-chat)
