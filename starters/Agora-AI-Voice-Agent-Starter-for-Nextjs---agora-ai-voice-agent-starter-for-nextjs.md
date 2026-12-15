# Deploy Agora AI Voice Agent Starter for Next.js on Railway

Build a real-time AI voice agent with Agora and Next.js.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/agora-ai-voice-agent-starter-for-nextjs)

## About

Build a real-time AI voice agent with this open-source Next.js starter powered by the [Agora Conversational AI Engine](https://www.agora.io/en/products/conversational-ai-engine/). It includes browser-based voice conversations, live transcription, voice visualization, and real-time latency monitoring.

Railway hosts the Next.js frontend and backend APIs as a single service. Agora handles real-time audio streaming and orchestrates the conversational AI pipeline.

| Component | Default Provider |
|---|---|
| Real-Time Communication | Agora RTC |
| Speech-to-Text (STT) | Deepgram Nova-3 |
| Large Language Model (LLM) | OpenAI GPT-4o mini |
| Text-to-Speech (TTS) | MiniMax |

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| agent-quickstart-nextjs | [AgoraIO-Conversational-AI/agent-quickstart-nextjs](https://github.com/AgoraIO-Conversational-AI/agent-quickstart-nextjs) | Web service |

## Environment variables

| Variable | Description |
| --------- | ----------- |
| `NEXT_PUBLIC_AGORA_APP_ID` | App ID from Agora Console → Project Management → your Conversational AI project. |
| `NEXT_AGORA_APP_CERTIFICATE` | Server-only App Certificate from the same Agora Console project. Enable Conversational AI for this project. |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, CSS, JavaScript, Dockerfile

[View on Railway →](https://railway.com/deploy/agora-ai-voice-agent-starter-for-nextjs)
