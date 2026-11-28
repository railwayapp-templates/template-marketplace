# Deploy SillyTavern on Railway

Chat with AI characters through OpenAI, Claude, OpenRouter or Ollama.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/sillytavern-ai-chat)

## About

![SillyTavern logo](https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/sillytavern.png)

SillyTavern is an open source **AI chat frontend** for character roleplay, storytelling and power-user LLM chat. It does not run a model itself. Instead it connects to the model you choose, from OpenAI, Anthropic Claude, Google Gemini, OpenRouter, DeepSeek or Mistral to self-hosted backends such as Ollama, KoboldCpp, llama.cpp and text-generation-webui, and gives you character cards, group chats, lorebooks, personas, deep prompt control and a large extension ecosystem. It is AGPL-3.0 licensed with about 35,600 GitHub stars, and release 1.19.0 shipped in September 2026. This template runs SillyTavern on Railway with a persistent volume, user accounts turned on, a generated admin password, and a fix that makes login rate limiting work behind Railway's proxy. Character.AI's c.ai+ costs $9.99/month and keeps you on its own models and filters. SillyTavern on Railway costs about $5/month plus whatever your chosen API charges.

---

Running SillyTavern on your own computer works until you want to chat from your phone, share it with a friend, or keep it running all day. Hosting it puts the same app at a private HTTPS address, with your library stored in one place.

**Character cards.** Import characters as PNG cards with embedded data, including cards from popular community sites, or create your own with a description, personality, example dialogue and first message.

**Group chats.** Put several characters in one conversation and choose how turns are taken, for party adventures or writing rooms.

**World Info and lorebooks.** Store lore, places and facts as keyword-triggered entries, so details enter the prompt only when they come up and save tokens.

**Personas.** Define who you are in the story and switch personas per chat or character.

**Prompt control.** Edit system prompts, instruct templates, context templates, sampler settings and presets, and see exactly what is sent to the model.

**Data Bank.** Attach documents and web pages to a chat or character and let built-in retrieval add relevant parts to the prompt.

**Extensions.** Add image generation with Stable Diffusion, FLUX or DALL-E, text-to-speech, character expression sprites, chat summaries, translation and web search, plus community extensions from GitHub.

**Branching and swipes.** Regenerate replies, swipe between alternatives, edit any message and branch a chat from any point.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| sillytavern | [gridalpha/sillytavern-railway](https://github.com/gridalpha/sillytavern-railway) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port SillyTavern listens on inside the container; the Railway domain points here. Leave it at 8000. |
| `ST_ADMIN_PASSWORD` | (secret) | Generated password for the admin login; copy it from here to sign in. |
| `SILLYTAVERN_SESSIONTIMEOUT` | 604800 | Seconds of inactivity before you're signed out (604800 is 7 days). |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/home/node/app/data`

**Category:** Other · **Languages:** Shell, Dockerfile

[View on Railway →](https://railway.com/deploy/sillytavern-ai-chat)
