# Deploy Lead Follow-Up Board for Freelancers on Railway

Day 2/5/9 quote follow-up board for freelancers. No dependencies.

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/lead-follow-up-board-for-freelancers)

## About

Self-hosted Day 2/5/9 quote follow-up board for freelancers. Add a lead, get follow-up dates and copy-ready messages. No dependencies. Quotes die from silence, not price: add the client name, service, quote amount and sent date, and the board shows when to follow up and what to say, without opening with an apology.

This template deploys a single small Python service from the public GitHub repository faasss/lead-follow-up-board. It uses only the Python standard library, so there are no packages to install and no database to configure. The app reads the PORT environment variable provided by Railway and serves the board on the generated domain. Leads are stored in a local JSON file (DATA_FILE, default leads.json), each lead can be marked open, replied, won or lost, and sample data is marked as sample. A /health endpoint returns {"ok":true}.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| lead-follow-up-board | [faasss/lead-follow-up-board](https://github.com/faasss/lead-follow-up-board) | Worker |

**Category:** Other · **Languages:** Procfile

[View on Railway →](https://railway.com/deploy/lead-follow-up-board-for-freelancers)
