# Deploy Open Intelligent UI on Railway

Open-source ChatGPT-style UI: answers stream as interactive interface.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/open-intelligent-ui)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template/open-intelligent-ui?utm_medium=integration&utm_source=button&utm_campaign=open-intelligent-ui)

This template deploys [Open Intelligent UI](https://github.com/thesysdev/open-intelligent-ui), an open-source implementation of the "Intelligent UI" pattern introduced in ChatGPT, built on [OpenUI](https://openui.com). Ask "I'm in San Francisco for a day, plan a sightseeing route" and the answer arrives as a map, photos and an itinerary you can edit, not a paragraph. One Next.js service, no database, and you bring your own model key.

One service, `web`. Railpack reads `engines.node` from `package.json` and provisions Node 24, runs `npm run build`, then `next start`. There is no Dockerfile step and no image to pin: the build comes from the upstream repository on every deploy.

No database and no volume are attached. Conversations are stored in the browser's local storage, so a redeploy loses nothing on the server and there is no data to back up or migrate. Runtime calls leave the container for three things: your model endpoint, the public OSRM demo server for street routes, and Wikipedia/Wikimedia for photo search.

One model path is active at a time, chosen at boot by what is set: if `LLM_BASE_URL` has a value, the app talks to that OpenAI-compatible endpoint; otherwise, if `MODEL_PROVIDER=ollama` or `OLLAMA_MODEL` is set, it talks to Ollama; otherwise it falls back to the OpenUI Gateway at `https://api.thesys.dev/v1/embed`. Both path selectors ship empty, so **the gateway path is what runs until you set `LLM_BASE_URL`**. The two keys are alternatives: set `THESYS_API_KEY`, or set `LLM_BASE_URL` and `LLM_API_KEY` together, never both. If neither is set the app says so on the first message rather than failing silently.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Open Intelligent UI | [thesysdev/open-intelligent-ui](https://github.com/thesysdev/open-intelligent-ui) | Worker |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `LLM_MODEL` | - | Required when `LLM_BASE_URL` is set. Model id that endpoint serves, e.g. `openai/gpt-6.1-sol` on OpenRouter. |
| `LLM_API_KEY` | (secret) | Required when `LLM_BASE_URL` is set. Ignored while `LLM_BASE_URL` is empty. Key for that endpoint. OpenRouter: `openrouter.ai/keys`. |
| `LLM_BASE_URL` | - | Optional, selects the model path. Any OpenAI-compatible base URL ending in `/v1`. Setting it switches off the thesys gateway, so use it with `LLM_API_KEY` instead of `THESYS_API_KEY`. |
| `THESYS_MODEL` | - | Gateway model id, defaults to `openai/gpt-6.1-sol` in the app. Ignored when `LLM_BASE_URL` is set. |
| `THESYS_API_KEY` | (secret) | Default path key, from `thesys.dev`. Used while `LLM_BASE_URL` is empty. The two keys are alternatives: set this one OR `LLM_BASE_URL` + `LLM_API_KEY`. |
| `LLM_REASONING_EFFORT` | low | `low`, `medium`, `high`, or `default` = send no reasoning param. Both paths. Use default if the model rejects it. |

## Configuration

- **Healthcheck:** `/`

**Category:** AI/ML · **Languages:** TypeScript, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/open-intelligent-ui)
