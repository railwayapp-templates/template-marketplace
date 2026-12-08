# Deploy Forma on Railway

3D modelling engine for AI agents: private API, renders, STL/GLB/STEP.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/forma)

## About

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/forma?referralCode=sLjDXb&utm_medium=integration&utm_source=button&utm_campaign=forma)

[Forma](https://github.com/wrong-nebula/forma) is a pure-Rust headless 3D modelling engine built for AI agents: a compact pipe language (`box | bevel | cut`), watertight booleans, a built-in renderer with no GPU, and export to GLB, STL, OBJ, 3MF and STEP. This template runs Forma's own HTTP server, a pinned release, as a private API on one HTTPS address, so agents, scripts and apps anywhere can model, render and convert 3D parts without installing anything.

- **Locked from the first second.** Forma's server has no login of its own. This template puts a gate in front of it and generates `FORMA_API_KEY` at deploy. Every API call needs it as `Authorization: Bearer ‹key›`; without it the answer is 401. Only the healthcheck and a static how-to page are open.
- **Tiny and stateless.** The server is a 2.6 MB static binary that used about 10–60 MB of RAM in testing, so it fits the 0.5 GB Free plan with plenty of room. It keeps nothing on disk, so there is no volume and nothing to back up.
- **Renders without a GPU.** `format: "png"` returns a 4-view studio render and `"svg"` a dimensioned blueprint, straight from the CPU.
- **A clear page instead of a crash loop.** If the key is missing or weak, the service shows a page that says what to fix and starts nothing.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| forma | [two-workspaces/forma](https://github.com/two-workspaces/forma) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | Port of the gate behind the Railway domain; leave it at 8080. |
| `FORMA_API_KEY` | (secret) | Bearer key for the API: clients send Authorization: Bearer <key>. Generated; at least 32 letters or digits. |
| `FORMA_WORKERS` | 2 | How many models run at once (1-64). Raise it with the service's CPU. |

## Configuration

- **Healthcheck:** `/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** AI/ML · **Languages:** Shell, HTML, Dockerfile

[View on Railway →](https://railway.com/deploy/forma)
