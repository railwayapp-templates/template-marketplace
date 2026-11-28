# Deploy gorse-in-one on Railway

Gorse is an AI powered open-source recommender system written in Go.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/gorse-in-one)

## About

Gorse is an AI powered open-source recommender system written in Go. Gorse aims to be a universal open-source recommender system that can be quickly integrated into a wide variety of online services. By importing items, users, and interaction data into Gorse, the system will automatically train models to generate recommendations for each user.

This template deploys Gorse in its **gorse-in-one** form: a single container that runs the master, server, and worker nodes together. The master trains models and hosts the dashboard, the server answers recommendation API requests, and the worker generates recommendations in the background. Running all three in one process keeps the setup simple and cheap, with one service to deploy and monitor.

Gorse stores its data in a database and keeps intermediate results in a cache store, so the template connects the Gorse service to those databases over Railway's private network. The dashboard and RESTful API are served on a public Railway domain (port 8088). You can add or remove data and cache backends through environment variables, and you can later split Gorse into separate master, server, and worker services if you need to scale.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| zhenghaoz/gorse-in-one | `zhenghaoz/gorse-in-one` | Worker |

## Configuration

- **Start command:** `/usr/bin/gorse-in-one --playground`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/gorse-in-one)
