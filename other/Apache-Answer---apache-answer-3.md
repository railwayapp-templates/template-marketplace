# Deploy Apache Answer on Railway

Q&A platform for forums, help centers and knowledge bases

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/apache-answer-3)

## About

[Apache Answer](https://github.com/apache/answer) is a Q&A platform for teams of any size: a community forum, help center or internal knowledge base where people ask questions, vote on answers and collect them in one searchable place.

This template runs the official `apache/answer` image with a persistent volume at `/data`, so your database file, uploads and settings survive redeploys. On first visit Answer opens its install wizard: choose SQLite as the database (no separate database service needed), set the site name and URL, and create the admin account.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Apache Answer | `apache/answer:2.0.3` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/data`

**Category:** Other

[View on Railway →](https://railway.com/deploy/apache-answer-3)
