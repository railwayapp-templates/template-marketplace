# Deploy TradingAgents on Railway

Run LLM analyst, researcher and risk agents on any stock ticker.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tradingagents-ai-stock-analysis)

## About

![TradingAgents logo](https://res.cloudinary.com/asset-cloudinary/image/upload/v1777574805/tradingagents_e0fxrs.png)

TradingAgents is an open source **multi-agent LLM framework for stock analysis** from Tauric Research. It models a small trading firm: analyst agents study fundamentals, news, sentiment and technical indicators; bullish and bearish researchers debate the findings; a trader drafts a plan; and a risk team and portfolio manager settle on a final rating such as Buy, Hold or Sell, with every report kept. It works with OpenAI, Anthropic Claude, Google Gemini, xAI Grok, DeepSeek, OpenRouter and any OpenAI-compatible endpoint, and pulls market data from Yahoo Finance or Alpha Vantage. The framework is Apache-2.0 licensed with about 122,000 GitHub stars, and v0.7.1 shipped in October 2026. This template wraps it in a small FastAPI server with a web form, live logs and downloadable reports, plus a volume for results, cache and agent memory. Hosting costs about $5/month on Railway plus the LLM tokens each run uses. It is a research tool, not financial advice.

---

A single chatbot prompt about a stock gives you one opinion. TradingAgents splits the job into roles and makes them argue, which surfaces risks a single answer often skips.

**Analyst team.** The fundamentals analyst reads financial statements and filings, the sentiment analyst gauges social and news mood, the news analyst follows company and macro events, and the market analyst computes indicators such as MACD, RSI and moving averages. You choose which analysts run.

**Researcher debate.** A bull and a bear researcher argue over the analyst reports for as many rounds as you set, and a research manager writes the investment plan.

**Trader and risk team.** The trader turns the plan into a proposal. Aggressive, neutral and conservative risk analysts debate it, and the portfolio manager makes the final call.

**Two model tiers.** A deep-thinking model handles the debates and final decisions, while a cheaper quick model handles data gathering, so you can balance quality and cost.

**Memory.** The agents keep a decision log on the volume and can learn from how earlier calls played out.

**Full reports.** Every run stores each agent's report and both debates. The web UI shows them when the job finishes, and you can download the whole run as JSON.

---

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| TradingAgents | [praveen-ks-2001/TradingAgents-Railway-Template](https://github.com/praveen-ks-2001/TradingAgents-Railway-Template) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8000 | Port the web app listens on; the Railway domain points here. |
| `XAI_API_KEY` | (secret) | Optional: xAI key to use Grok models. |
| `GOOGLE_API_KEY` | (secret) | Optional: Google key to use Gemini models. |
| `OPENAI_API_KEY` | (secret) | OpenAI key; OpenAI is the default model provider. |
| `DEEPSEEK_API_KEY` | (secret) | Optional: DeepSeek key to use DeepSeek models. |
| `ANTHROPIC_API_KEY` | (secret) | Optional: Anthropic key to use Claude models. |
| `OPENROUTER_API_KEY` | (secret) | Optional: OpenRouter key for many models through one account. |
| `ALPHA_VANTAGE_API_KEY` | (secret) | Optional: Alpha Vantage key for richer market data. |
| `TRADINGAGENTS_MEMORY_LOG` | /data/memory/trading_memory.md | File on the volume where the agents remember past analyses. |
| `TRADINGAGENTS_RESULTS_DIR` | /data/logs | Folder on the volume for saved trade decisions. |
| `TRADINGAGENTS_DATA_CACHE_DIR` | /data/cache | Folder on the volume that caches downloaded market data. |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** AI/ML · **Languages:** HTML, Python, Dockerfile, Shell

[View on Railway →](https://railway.com/deploy/tradingagents-ai-stock-analysis)
