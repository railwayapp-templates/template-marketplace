# Deploy Chatbot UI on Railway

Multi-model ChatGPT-style chat UI, backed by your Supabase project.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/dSKMsy)

## About

Chatbot UI is an open-source AI chat interface built with Next.js, TypeScript, and Tailwind CSS. It supports multiple AI model providers — including OpenAI, Anthropic, Google, and Ollama — and offers a polished chat experience with folders, prompt templates, conversation history, and more.

Chatbot UI v2.0 is a Next.js application that uses a [Supabase](https://supabase.com/) project for authentication, conversation storage and user settings. Railway hosts the Next.js app; Supabase provides the database and auth. The app won't work until the Chatbot UI database schema has been pushed to your Supabase project, so do the setup below before or right after deploying.

Upstream Chatbot UI is no longer actively maintained: the last commit to its main branch was on 22 June 2024.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| chatbot-ui | [mckaywrigley/chatbot-ui](https://github.com/mckaywrigley/chatbot-ui) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 3000 | Port the app listens on. |
| `OPENAI_API_KEY` | (secret) | Optional server-side OpenAI key shared by all users. |
| `NEXT_PUBLIC_SUPABASE_URL` | - | Your Supabase project URL (Supabase → Settings → API). |
| `SUPABASE_SERVICE_ROLE_KEY` | - | Supabase service role key (Supabase → Settings → API). Keep it secret. |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | - | Supabase anon public key (Supabase → Settings → API). |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** TypeScript, PLpgSQL, JavaScript, CSS, Shell

[View on Railway →](https://railway.com/deploy/dSKMsy)
