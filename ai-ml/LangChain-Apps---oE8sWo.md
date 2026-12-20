# Deploy LangChain Apps on Railway

LangChain research, summaries, news & doc chat with OpenAI and pgvector

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/oE8sWo)

## About

LangChain is an open-source framework for building applications with large language models. This template deploys a single Streamlit app with four practical LangChain tools, backed by OpenAI models, your choice of web search API, and Postgres with pgvector.

The app is built from the root of the [alphasecio/langchain-examples](https://github.com/alphasecio/langchain-examples) repository and runs alongside a pgvector-enabled Postgres database on Railway's private network. The vector table is created automatically on first use, and uploaded documents persist on the database volume. Set `OPENAI_API_KEY` and at least one search provider key (Tavily, Exa, Firecrawl, Parallel, Perplexity, TinyFish, Serper or SerpApi), or enter keys in the app sidebar at runtime, where they last only for that browser session.
> **Set `APP_PASSWORD` if you put API keys in the template variables.** It is optional and empty by default. Without it, anyone who finds your app's URL can use your keys, spend your credits, and read or delete documents in your library. If you leave the server-side keys empty and enter them in the sidebar instead, the app is safe to leave open.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| pgvector | `pgvector/pgvector:pg18` | Database |
| langchain | [alphasecio/langchain-examples](https://github.com/alphasecio/langchain-examples) (branch: main) | Web service |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `POSTGRES_DB` | pgvector | railway | Database created on first start |
| `DATABASE_URL` | pgvector | - | Private-network connection string used by the app |
| `POSTGRES_USER` | pgvector | (secret) | Postgres superuser name |
| `POSTGRES_PASSWORD` | pgvector | (secret) | Postgres superuser password, generated at deploy |
| `PORT` | langchain | 8501 | Port Streamlit listens on |
| `EXA_API_KEY` | langchain | (secret) | Exa web search API key (optional; set at least one here or enter it in the app sidebar) |
| `APP_PASSWORD` | langchain | (secret) | Password to open the app. Strongly recommended if you set API keys here, otherwise anyone with the URL can use them |
| `DATABASE_URL` | langchain | - | Postgres connection string over the private network |
| `OPENAI_MODEL` | langchain | gpt-6.1-terra | Default OpenAI model; can be switched in the app sidebar |
| `OPENAI_API_KEY` | langchain | (secret) | Your OpenAI API key (platform.openai.com/api-keys). Optional: leave empty and enter it in the app sidebar instead. |
| `SERPER_API_KEY` | langchain | (secret) | Serper web search API key (optional; set at least one here or enter it in the app sidebar) |
| `TAVILY_API_KEY` | langchain | (secret) | Tavily web search API key (optional; set at least one here or enter it in the app sidebar) |
| `SERPAPI_API_KEY` | langchain | (secret) | SerpApi web search API key (optional; set at least one here or enter it in the app sidebar) |
| `PARALLEL_API_KEY` | langchain | (secret) | Parallel web search API key (optional; set at least one here or enter it in the app sidebar) |
| `TINYFISH_API_KEY` | langchain | (secret) | TinyFish web search API key (optional; set at least one here or enter it in the app sidebar) |
| `FIRECRAWL_API_KEY` | langchain | (secret) | Firecrawl web search API key (optional; set at least one here or enter it in the app sidebar). Sign up: https://www.firecrawl.dev/referral?rid=XNXRER8X |
| `PERPLEXITY_API_KEY` | langchain | (secret) | Perplexity web search API key (optional; set at least one here or enter it in the app sidebar) |

## Configuration

- **Volume:** `/var/lib/postgresql`
- **Start command:** `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`
- **Healthcheck:** `/_stcore/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python

[View on Railway →](https://railway.com/deploy/oE8sWo)
