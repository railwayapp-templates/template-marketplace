# Deploy LlamaIndex Apps on Railway

LlamaIndex apps to chat with PDFs (LlamaParse) and summarize URLs (Gemini)

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/GpZ0J4)

## About

LlamaIndex is an open-source framework for building LLM-powered applications over your own data. This template deploys two Streamlit apps from the [alphasecio/llama-index](https://github.com/alphasecio/llama-index) repository: one for chatting with PDFs using LlamaParse and OpenAI, and one for summarizing web pages using Google Gemini.

Each app is its own Railway service, built from a folder in the repository and started with `streamlit run streamlit_app.py`. No database or volume is needed. API keys are entered in each app's sidebar at runtime and last only for that browser session, so nothing is stored on the server and the template needs no key variables.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| chat-with-pdf | [alphasecio/llama-index](https://github.com/alphasecio/llama-index) (branch: main) (root: /chat-with-pdf) | Web service |
| summarize-url | [alphasecio/llama-index](https://github.com/alphasecio/llama-index) (branch: main) (root: /summarize-url) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `PORT` | chat-with-pdf | 8501 | Port Streamlit listens on; Railway routes public traffic to it. |
| `PORT` | summarize-url | 8501 | Port Streamlit listens on; Railway routes public traffic to it. |

## Configuration

- **Start command:** `streamlit run streamlit_app.py --server.port $PORT --server.address 0.0.0.0`
- **Healthcheck:** `/_stcore/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python

[View on Railway →](https://railway.com/deploy/GpZ0J4)
