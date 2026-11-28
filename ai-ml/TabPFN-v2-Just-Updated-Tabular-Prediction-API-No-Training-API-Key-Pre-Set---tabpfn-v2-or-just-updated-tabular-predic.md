# Deploy TabPFN v2 | (Just Updated) Tabular Prediction API, No Training, API Key Pre-Set on Railway

TabPFN v2 tabular prediction API: classify and regress tables, no training

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/tabpfn-v2-or-just-updated-tabular-predic)

## About

A tabular prediction API classifies or forecasts values in a table over plain HTTP, with no model to train. This template serves TabPFN v2, Prior Labs' pretrained tabular foundation model, on CPU with PyTorch behind one authenticated HTTP API. The weights are inside the image, an API key is generated at deploy, and no GPU is needed.

Built with PriorLabs-TabPFN.

TabPFN v2 is a transformer pretrained on millions of synthetic tables (Hollmann et al., Nature, January 2025). You hand it a small labelled table and the rows you want scored, and it answers in one forward pass: no training loop, no hyperparameters to tune, missing values and categorical columns handled for you. It suits tables of up to a few thousand rows, which is where gradient-boosted trees usually need tuning. This template runs Prior Labs' own `tabpfn` package (v10.2.0, the newest release) with the TabPFN-2 classifier and regressor checkpoints, behind a small FastAPI server.

`POST /v1/predict` takes JSON: `task` (`classification` or `regression`), `X_train` (a list of rows; each value a number, a string for a categorical column, or `null`), `y_train` (one target per row), `X_test` (the rows to score), and optionally `quantiles` (regression, for example `[0.1, 0.5, 0.9]`), `n_estimators` (1 to 16, default 4) and `seed`. Classification returns `classes`, `predictions` and a `probabilities` row per scored row; regression returns `predictions` and, when asked, a list per quantile. `GET /v1/models` lists the model and the limits in force. Every response carries `X-Built-With: PriorLabs-TabPFN`.

The weights are in the image, so nothing downloads at boot. `/health` answers 503 while the checkpoints load and warm, then 200 (about 3 seconds). One prediction runs at a time and up to 3 requests may wait; a fourth answers `429` with `Retry-After: 30`. A request that cannot finish within 240 seconds answers `504` before Railway's edge cuts the connection at about five minutes. Tables over 1,000 training rows, 1,000 scored rows, 100 columns, 120,000 cells or 10 classes answer `413` before any work is done. Data is held in memory for one request and never logged or written to disk.

**Measured on Railway, 8 vCPU**, wall-clock over the public URL with the default 4 estimators, random numeric data (2026-11-24):

| Request | Seconds |
|---|---|
| 100 training rows, 20 scored, 5 columns, classification | 0.4 |
| 1,000 training rows, 200 scored, 20 columns, classification | 4.7 |
| 1,000 training rows, 200 scored, 10 columns, regression | 2.5 |
| 1,000 training rows, 1,000 scored, 50 columns, classification | 21.7 |
| 1,000 training rows, 1,000 scored, 60 columns, 16 estimators (the most the limits allow) | 96 |

Memory peaked at 0.87 GB across those requests (Railway's per-minute metric, so a short spike could be higher), and CPU use reached the 8 vCPU the service gets by default; the entrypoint sizes PyTorch's thread pool from the container's CPU quota.

**Limits.** Tables only: no text, images or time-series forecasting. At most 10 classes. The default limit is 1,000 training rows, the size TabPFN-2 is documented for on CPU; raise `MAX_TRAIN_ROWS` yourself at the cost of speed and memory. A test value of a categorical column that never appeared in the training rows is treated as missing. Predictions come from a statistical model and can be wrong; do not use them alone for decisions that affect people.

**Licence and permitted use.** The wrapper and the `tabpfn` package are Apache-2.0. The weights `Prior-Labs/TabPFN-v2-clf` and `Prior-Labs/TabPFN-v2-reg` are not gated (read 2026-11-24) and carry the Prior Labs License 1.1, "a derivative of the Apache 2.0 license with a single modification: the added Paragraph 10". Its grant reads "a perpetual, worldwide, non-exclusive, no-charge, royalty-free, irrevocable copyright license to reproduce, prepare Derivative Works of, publicly display, publicly perform, sublicense, and distribute the Work", so commercial use is allowed. Paragraph 10 requires attribution: "You shall (A) provide a copy of this License with any such materials; and (B) prominently display 'Built with PriorLabs-TabPFN' on each related website, user interface, blogpost, about page, or product documentation." The licence text ships in the image at `/licenses/PriorLabs-TabPFN-v2-LICENSE`, and this page and every API response carry the attribution; if you put your own interface or documentation in front of this API, display "Built with PriorLabs-TabPFN" there too. Only the TabPFN-2 weights are licensed this way: Prior Labs' newer TabPFN-2.5, 2.6, 3 and 3.5 weights are non-commercial and gated, and this template never loads them.

### Agent contract

- Public URL: `https://RAILWAY_PUBLIC_DOMAIN` (the generated domain of the `tabpfn` service)
- Private URL: `http://tabpfn.railway.internal:8080`
- Credentials: the `API_KEY` variable of the `tabpfn` service
- Auth: `Authorization: Bearer $API_KEY` on every route except `GET /health`; no key or a wrong key answers `401`
- Health: `GET /health` returns 200 once the model is loaded (503 while loading, a few seconds)

```bash

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| tabpfn | `ghcr.io/bon5co/tabpfn-railway:1.0.0@sha256:50cb7ae1d157d15c32e25ded396962100a6300356f41910620c4c268f164ddb1` | Web service |

## Environment variables

| Variable | Default |
| --------- | ------- |
| `API_KEY` | (secret) |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/tabpfn-v2-or-just-updated-tabular-predic)
