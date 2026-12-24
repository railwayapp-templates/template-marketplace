# Deploy LangChain Pinecone on Railway

LangChain doc chat, research and summaries with OpenAI and Pinecone

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/Rg70kF)

## About

LangChain is an open-source framework for building applications with large language models, and Pinecone is a fully managed vector database. This template deploys a single Streamlit app with four practical LangChain tools, backed by OpenAI models, your choice of web search API, and a Pinecone serverless index for your documents.

The app is built from the root of the [alphasecio/langchain-examples](https://github.com/alphasecio/langchain-examples) repository with `VECTOR_STORE=pinecone`, so no database runs on Railway. On first use it creates a serverless index in your Pinecone project (1536 dimensions, cosine, AWS `us-east-1`, which the free Starter plan supports), named by `PINECONE_INDEX` (default `langchain-examples`). Set `OPENAI_API_KEY`, `PINECONE_API_KEY` and at least one search provider key (Tavily, Exa, Firecrawl, Parallel, Perplexity, TinyFish, Serper or SerpApi), or enter keys in the app sidebar at runtime, where they last only for that browser session.

> **Set `APP_PASSWORD` if you put API keys in the template variables.** Without it, anyone who finds your app's URL can use your keys, spend your credits, and read or delete documents in your Pinecone index.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| langchain | [alphasecio/langchain-examples](https://github.com/alphasecio/langchain-examples) (branch: main) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8501 | Port Streamlit listens on |
| `EXA_API_KEY` | (secret) | Exa web search API key (optional; set at least one here or enter it in the app sidebar) |
| `APP_PASSWORD` | (secret) | Password to open the app. Strongly recommended, since API keys are stored on the server |
| `OPENAI_MODEL` | gpt-6.1-terra | Default OpenAI model; can be switched in the app sidebar |
| `VECTOR_STORE` | pinecone | Vector store for Chat with Docs (pinecone or pgvector) |
| `OPENAI_API_KEY` | (secret) | Your OpenAI API key (platform.openai.com/api-keys). Optional: leave empty and enter it in the app sidebar instead. |
| `PINECONE_INDEX` | langchain-examples | Pinecone index name; created as a serverless index if it doesn't exist |
| `SERPER_API_KEY` | (secret) | Serper web search API key (optional; set at least one here or enter it in the app sidebar) |
| `TAVILY_API_KEY` | (secret) | Tavily web search API key (optional; set at least one here or enter it in the app sidebar) |
| `SERPAPI_API_KEY` | (secret) | SerpApi web search API key (optional; set at least one here or enter it in the app sidebar) |
| `PARALLEL_API_KEY` | (secret) | Parallel web search API key (optional; set at least one here or enter it in the app sidebar) |
| `PINECONE_API_KEY` | (secret) | Your Pinecone API key (app.pinecone.io). Optional: leave empty and enter it in the app sidebar instead. |
| `TINYFISH_API_KEY` | (secret) | TinyFish web search API key (optional; set at least one here or enter it in the app sidebar) |
| `FIRECRAWL_API_KEY` | (secret) | Firecrawl web search API key (optional; set at least one here or enter it in the app sidebar). Sign up: https://firecrawl.link/alphasec |
| `PERPLEXITY_API_KEY` | (secret) | Perplexity web search API key (optional; set at least one here or enter it in the app sidebar) |

## Configuration

- **Start command:** `streamlit run app.py --server.port $PORT --server.address 0.0.0.0`
- **Healthcheck:** `/_stcore/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Python

[View on Railway →](https://railway.com/deploy/Rg70kF)
