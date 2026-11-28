# Deploy Open Fiesta | (Just Updated) Multi-Model AI Chat, Compare ChatGPT, Gemini And Llama Side By Side on Railway

Open Fiesta multi-model AI chat UI for OpenRouter, Gemini and Ollama

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-fiesta-or-just-updated-multi-model-)

## About

**Built for an LLM agent to deploy and use.** The deploy form has nothing to fill in: the service has no account system, no database and no secret of its own, so there is no step to do by hand after the deploy. Open Fiesta is an open-source (MIT) chat interface that sends one prompt to many AI models at once and shows the answers side by side, with support for OpenRouter, Google Gemini, Mistral, Ollama and a set of free models. The contract below lists the address, the endpoints and one script that was run against a fresh deploy.

This template runs one service from the upstream Open Fiesta image (`ghcr.io/jaainil/open-fiesta-ghcr`, the newest build upstream publishes, pinned by digest). It is a Next.js server that listens on Railway's injected `PORT`, so the public domain and the healthcheck reach the same port. The app is stateless: conversations, settings and provider keys are kept in the visitor's browser, so the template has no volume and nothing to back up.

**Keys are entered in the browser.** After the deploy, open the service domain, choose Settings and paste your own OpenRouter, Gemini, Mistral or Ollama details. The server forwards them to the provider for that one request and does not store them. The template deliberately sets no provider key as a variable, so a public domain can never spend yours.

**Know what the upstream app does before you share the domain.** The free-model route (`/api/open-provider`) falls back to a shared Pollinations token written into the upstream source when no key is supplied, so those models work out of the box but share one upstream allowance with everyone using that token. The Ollama routes (`/api/ollama`, `/api/ollama/validate`) fetch whatever `baseUrl` the request names, so anyone who can reach the domain can make the server request an address of their choice. Keep the domain to people you trust, or put it behind an access proxy, if that matters to you.

### Agent contract

- Public URL: `https://RAILWAY_SERVICE_OPEN_FIESTA_URL` (the generated domain of the `open-fiesta` service)
- Private URL: `http://open-fiesta.railway.internal:8080`
- Credentials: none to present. There is no login and the template defines no variables; a provider key (OpenRouter, Gemini, Mistral) is supplied by the caller in the request body or in the browser settings, never read from the server
- Auth: no header or cookie. Endpoints are `POST` with a JSON body: `/api/openrouter/validate` (`slug`, optional `apiKey`), `/api/open-provider` (`model`, `messages`, optional `apiKey`), `/api/ollama/validate` (`slug`, `baseUrl`); a missing field answers `400`
- Health: `GET /` returns 200

```bash
#!/bin/sh

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| open-fiesta | `ghcr.io/jaainil/open-fiesta-ghcr:latest@sha256:404737ed2e4dd8a9bc1967edd35fd5b5b5e9f75042eba4a7b9de93936a1c851b` | Web service |

## Configuration

- **Healthcheck:** `/`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/open-fiesta-or-just-updated-multi-model-)
