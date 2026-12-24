# Deploy Vibe-Trading on Railway

Vibe-Trading AI finance research agent with backtests and paper trading

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/vibe-trading-2)

## About

[Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) is an AI agent for market research. You ask a question in plain language and it pulls prices, filings and news, writes and runs backtests, compares strategies, keeps paper-trading accounts and can run research on a schedule with results sent to Telegram, Discord or email. This template runs its server and web UI on Railway, so scheduled research and alerts keep going when your computer is off.

The template builds Vibe-Trading v0.1.21 from source with upstream's own Dockerfile steps. Upstream doesn't publish versioned images, so building a tagged release is how the version stays fixed; it moves forward after each new release passes the same test as below. Everything the app writes lives on one volume at `/data`: your model settings, memory, research projects, chat sessions, backtest runs and uploads.

Access is locked by `API_AUTH_KEY`, which Railway generates for each deploy. With it set, Vibe-Trading refuses every API request that doesn't carry the key. To use the web UI, copy the key from this service's Variables, open the app, go to Settings and paste it into **Server API key**. Your browser keeps it, so you do this once per browser. Anyone with the key has full access to the app, so treat it like a password; to replace it, change the variable and redeploy.

Pick your model in the app's setup (Settings, then the model section): OpenRouter, OpenAI, Anthropic, DeepSeek and others. The choice and its key are saved on the volume. Model size matters for backtests. In testing, `openai/gpt-5-mini` answered chat fine but wrote strategy code the backtest engine rejected, while `deepseek/deepseek-v4-pro` (upstream's suggested OpenRouter model) ran the same backtest correctly.

Backtest code the agent writes runs in a separate process with a trimmed environment. It's the same setup as upstream's own Docker deployment: the server runs as a non-root user, so the extra step of switching that code to a second account is skipped there too.

Before publishing I tested it on Railway:
- The UI loaded, and the API answered 401 with no key or a wrong key.
- Saving OpenRouter and `deepseek/deepseek-v4-pro` through the settings API worked.
- A chat replied in about 6 seconds.
- A request to backtest a 20/50-day SMA crossover on SPY for 2024 downloaded the data, ran it in the engine in 71 seconds and reported a 16.48% return over 3 trades.
- After a redeploy, the model settings and the chat with the backtest result were still there.
- The server used about 0.3 GB of RAM idle and peaked at 0.53 GB around the backtest. Upstream's Docker setup allows up to 4 GB, which heavier multi-agent research can use.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Vibe-Trading | [dektionstudio/railway-template-images](https://github.com/dektionstudio/railway-template-images) (root: /vibe-trading) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8899 | Port the server listens on |
| `API_AUTH_KEY` | (secret) | Access key for the web UI and API. Paste it on the app's Settings page |

## Configuration

- **Healthcheck:** `/live`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Tags:** vibe-trading, trading, backtesting, ai-agents, finance · **Languages:** Shell, Dockerfile, JavaScript, TypeScript

[View on Railway →](https://railway.com/deploy/vibe-trading-2)
