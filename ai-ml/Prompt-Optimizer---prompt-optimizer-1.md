# Deploy Prompt Optimizer on Railway

Web tool for rewriting and improving AI prompts with any LLM

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/prompt-optimizer-1)

## About

[Prompt Optimizer](https://github.com/linshenkx/prompt-optimizer) is a web app that rewrites rough prompts into clearer, better structured ones, compares the results and works with OpenAI-compatible, Gemini, DeepSeek and other model providers.

This template runs the official `linshen/prompt-optimizer:latest` image (nginx on port 80). Open the public URL and add your own model provider and API key in the app's model settings; keys are stored in your browser, not on the server. The page is open to anyone who has the URL: to require a login, add the variables `ACCESS_PASSWORD` (and optionally `ACCESS_USERNAME`, default `admin`) in Railway and redeploy.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Prompt Optimizer | `linshen/prompt-optimizer:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/prompt-optimizer-1)
