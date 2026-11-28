# Deploy MaxKB Agents on Railway

MaxKB RAG agents with pgvector, Redis and a generated admin password

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/maxkb-agents)

## About

MaxKB is an open-source platform for knowledge-base question answering and AI agents. Upload documents or crawl a website into a knowledge base, and MaxKB splits and vectorizes them; agents you build in its console then answer from that knowledge with the language model you connect, through a shareable chat page, an embeddable widget or an OpenAI-compatible API. Workflows, custom tools and MCP tools extend what an agent can do.

The template runs the official MaxKB v2.10.9-lts community image, pinned by digest, with PostgreSQL 17 and pgvector for records, vectors and uploaded files, and Redis 8 for sessions, cache and the background vectorization queue. Each service has its own volume. The official image would start its own databases with published passwords and seed the admin user with the published password MaxKB@123..; here MaxKB connects only to the private PostgreSQL and Redis services, and the admin user gets a generated password before MaxKB is reachable, which you copy from the MaxKB service variables. Custom tool code cannot reach the project's private network. MaxKB's bundled embedding model works without any API key; add your own model provider for answers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| MaxKB | `1panel/maxkb:v2.10.9-lts@sha256:97810f4263ae95606322aa5786d6efc50891a7bccb7536368f04988d517f2701` | Web service |
| PostgreSQL | `pgvector/pgvector:0.8.7-pg17@sha256:b513c48566e4777cd3370451400000c78eda6a08131d68f4c31d4a76f27bd8fd` | Database |
| Redis | `redis:8.10.3-alpine@sha256:7958cfbb9d152f87dadfbc89f1b0b15938f0b81ff8982feb327476f4911935c3` | Database |

## Environment variables

| Variable | Service | Default | Description |
| --------- | ------- | ------- | ----------- |
| `TZ` | MaxKB | UTC | Time zone of the container's processes. |
| `PORT` | MaxKB | 8080 | Port MaxKB listens on; Railway's domain and health check use it. |
| `MAXKB_DB_HOST` | MaxKB | - | Referenced private PostgreSQL host. Required: MaxKB keeps every record and uploaded file there. |
| `MAXKB_DB_NAME` | MaxKB | - | Referenced PostgreSQL database name. |
| `MAXKB_DB_PORT` | MaxKB | 5432 | PostgreSQL port. |
| `MAXKB_DB_USER` | MaxKB | (secret) | Referenced PostgreSQL user. |
| `MAXKB_TIME_ZONE` | MaxKB | UTC | Time zone MaxKB uses for timestamps and scheduled triggers. |
| `MAXKB_REDIS_HOST` | MaxKB | - | Referenced private Redis host (cache, sign-in sessions and the vectorization queue). |
| `MAXKB_REDIS_PORT` | MaxKB | 6379 | Redis port. |
| `MAXKB_SECRET_KEY` | MaxKB | (secret) | Generated Django secret key that signs sign-in tokens. Changing it signs everyone out. |
| `MAXKB_DB_PASSWORD` | MaxKB | (secret) | Referenced PostgreSQL password. |
| `MAXKB_LANGUAGE_CODE` | MaxKB | en-US | Default language of MaxKB's messages (en-US, zh-CN or zh-Hant). |
| `MAXKB_ADMIN_PASSWORD` | MaxKB | (secret) | Generated password of the admin user, set before MaxKB is reachable. Sign in as admin with it. |
| `MAXKB_REDIS_PASSWORD` | MaxKB | (secret) | Referenced Redis password. |
| `MAXKB_DB_MAX_OVERFLOW` | MaxKB | 20 | Extra database connections each MaxKB process may open beyond its pool of 20; keeps all pools below PostgreSQL's 300 connections. |
| `MAXKB_DEFAULT_PASSWORD` | MaxKB | (secret) | Generated initial password for users the administrator creates (MaxKB's password rule: 8 to 20 characters with upper and lower case, a digit and a symbol). |
| `POSTGRES_DB` | PostgreSQL | maxkb | MaxKB database name. |
| `POSTGRES_USER` | PostgreSQL | (secret) | MaxKB database user. |
| `POSTGRES_PASSWORD` | PostgreSQL | (secret) | Generated database password (letters and digits only). |
| `REDIS_PASSWORD` | Redis | (secret) | Generated Redis password (letters and digits only). |

## Configuration

- **Start command:** `/bin/bash -ec "printf %s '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' | base64 -d | gzip -dc >/tmp/maxkb-start.sh; exec /bin/bash /tmp/maxkb-start.sh"`
- **Healthcheck:** `/admin/api/profile`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/opt/maxkb`
- **Start command:** `/bin/sh -ec "printf %s 'H4sIAAAAAAACA7VUXW/bRhB856+YkEZjqyalJkGAWEgBOXbykBhyJacJ4hrC6rgUDzresXdHfcT2fy9I6sNpYL/ljeDuzs7Ozl70rDuVuuvyIMKlcX5mefzXJxyWswULb+wRnCfrsbRUlmwTvMtZzB18zliQlTRV7HBBq4+nSLlknToYfRxEdYaGrXSba7JMCkkKsqAZP3dg7e26NFJ7VFrkpGecJrj8cDa4GkA6EEQuVQqTtVgYkVRLWmNhVFXwMaYsqHIMQmbZ5Zv/zx2Ucf73zFQ6RUFzdpBa+nQKy1nleINWmEp7WGN8smFvStZ129IYhZItSmsEO4fDWaWlMFZjaeycrTtuEJQRpIIIXEw5TaWewbFdsG2j71ixXW8qjo7hTPO7TQEpZZYOL3s9CKM1Cy+Ndv0gwsXg68fTydnp5GLwdTL8+3z0/tPwC4xuqluiNYYUjDlz2YpbU3aYsjJL+Jx8EkS42uVvVgfW7bKa1TXLBa88ayeNhtS4HI6vPozOx5Oz0yRw7BFzFQQZSXV4hFuwyA3CsvWIixtbnOCgE+LP3170wSvp8fpVH/dBIMgxwoPbHeLlYDz+MhydncT3IaQOgDDEHTrXzwbxN4q/9+I3N50j1L0Q/lSFonIeU4Zi79k6kE6Rypn0tdfUOkS/H7AjEVzXXaOfAO5DxDPGH69xg7u7p9vktGCQh2Jyvi4ROVkSdd8wyIyFpoL/J9f++/P4fNRHagKAF6QQLkhV/Pafg9uD27rwvlYgALYKNeFGk50irRyTmw7ucP2DMBuInRwEZZZsG6wHtytT1l5mkm0tDBphUqNr5w81o1QkNVJpGwus23m23tkcxgm0QVZZn7OFU+Rydo2HtUGYJGEQwfGsYO0hSNdapTCVh8ladzWnmOx90Fz1fvndBdmuktPu1k3/qm5Knrqdbj31o+HkyWCyM1D7iOxl2g+7n7PlWG/6McTGVk+Qvd55d1LvqEnu/AoOzQZ/1DJ6lNVW44e3NUnim1/HjFcskBoxZxvvX/XE5diWIBYoaDV58Na9fdnrBf8BUTZBhn0GAAA=' | base64 -d | gzip -dc >/tmp/postgres-start.sh; exec /bin/sh /tmp/postgres-start.sh"`
- **Volume:** `/var/lib/postgresql/data`
- **Start command:** `/bin/sh -ec "printf %s 'H4sIAAAAAAACA31UbW/bNhD+zl/xVA7WxItsdx0S1G4LdGsHDMPWIRmwYUVRMOTJulkiVR5lW0383wdK9mL3w/RJIo/3vB01ejK9YzeVUo1wQ5YFEnWI2ATdNBQm+FVvf/kBrZDs97WAo8BoU9Jl/yq8dDk7CImwd2oEiT4QtLOIJeFHqih0+NxSSyh8gPWmrclFrMlEH/iLjuzdJcQPRRYbH1aoW4mpWRvWvCZoBOrJzfuuiZ+zuXdVh4IrQsVrErDD1OqopyGxvYSGKbmy8EU6lVRqrja6w9pXbU2IpY6IZRJuAjcRJpCOJD37UjsriL4H7BsmJwLONYpAvWlDm6eCykv8tvCts0l+I/0ZrvWSQC6GrvHsIorgaxS8ZbcceCYHqSouJmqEP0pCo0U2Plgsfa8memg0gdc6Eox3BS8Huewkkj4Ig/F1nShX7GihRo/oT+UYP5bkYEPP72tZE/zmUettTbUPHSquOYIlRUBxDu1AazYpKjS+YtPB+LayfbtDcPus//F3MlFCETm1ShWaq/ML3INM6ZH1kPk+y7NxhtfffLcAbTni6vsFdkodXHiVnd3fvHv78+2n39/c3v75/ubtPN9lymghZGf3h7JdBnYKyDI8YPzhyZv8b51/meUvPo4vkMCRnXbpZwt3hIpipDCkbXmZxjlNVIbFQpFooz4knNERUL4kPLvCRzw8/E/rUqeJjahIS0z1ptRBm4SVKVWvLAfkzfGoKlP6jRvimA+hnO7W3uJ6NjtZVW2tZYXZ9bUaZuOT5fAqOzuvV5HqBrnFNNbNUJ0PJZO/+uci2x9JHj8e3g21k7SSjI54/d/+LsPLl+/e/6Tu2FmMkc/nY9X4EHH1/PqFSpqOyQ03tL+gHR0+C+mcAa0pdEJGSfLp+WyGZyrQ55YDJatxFK1KgIM3+c2JPae8M9W6NHBfpXHoo2hLBtNWwrTyRlf9b896s6KQP96PiZTYTyeFNQUcaVf/As5z/6QsBQAA' | base64 -d | gzip -dc >/tmp/redis-start.sh; exec /bin/sh /tmp/redis-start.sh"`
- **Volume:** `/data`

**Category:** AI/ML

[View on Railway →](https://railway.com/deploy/maxkb-agents)
