# Deploy OWASP Juice Shop on Railway

Deliberately vulnerable web app for security training and CTFs

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/owasp-juice-shop)

## About

[OWASP Juice Shop](https://github.com/juice-shop/juice-shop) is a deliberately insecure web application: an online juice shop that contains vulnerabilities from the whole OWASP Top Ten and many more flaws found in real-world applications. It is built for security training, awareness demos, CTFs and as a target for security tools.

**This application is vulnerable on purpose.** Use it only as a training target. Do not put real data, real credentials or anything of value in it, and do not connect it to your other systems.

This template runs the official `bkimminich/juice-shop` image. There are no accounts to set up: open the URL and the shop is ready, with the challenge scoreboard available inside the app. The app keeps its data inside the container, so the shop resets to a fresh state on every redeploy, which is what you want for a training target.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| OWASP Juice Shop | `bkimminich/juice-shop:latest` | Web service |

## Configuration

- **Networking:** Public domain with automatic HTTPS

**Category:** Other

[View on Railway →](https://railway.com/deploy/owasp-juice-shop)
