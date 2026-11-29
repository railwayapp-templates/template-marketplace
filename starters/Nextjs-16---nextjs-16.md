# Deploy Next.js 16 on Railway

Next.js 16 App Router starter: React 19, TypeScript, Tailwind CSS 4, shadcn/ui

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/nextjs-16)

## About

[Next.js](https://nextjs.org) is the React framework for full-stack web apps. This template deploys a minimal Next.js 16.4 starter with the App Router, React 19, [Tailwind CSS 4](https://tailwindcss.com), and [shadcn/ui](https://ui.shadcn.com), ready for you to build on.

Next.js runs on Railway as a single Node.js service. Railway builds it with Railpack (`npm run build`), starts it with `npm start`, and routes traffic to the `PORT` it provides. Server Components, Route Handlers, Cache Components, and image optimization all run in the same service, with no adapter needed. The template generates a public domain and gates each deploy on a `/api/health` healthcheck, so a broken build never replaces a working one. Push to your repo and Railway redeploys automatically.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| nextjs-approuter-shadcn | [codyde/nextjs-approuter-shadcn](https://github.com/codyde/nextjs-approuter-shadcn) | Web service |

## Configuration

- **Healthcheck:** `/api/health`
- **Networking:** Public domain with automatic HTTPS

**Category:** Starters · **Languages:** TypeScript, CSS, JavaScript

[View on Railway →](https://railway.com/deploy/nextjs-16)
