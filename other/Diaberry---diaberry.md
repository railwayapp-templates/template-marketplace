# Deploy Diaberry on Railway

A private diary for people with type 1 diabetes who use a loop

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/diaberry)

## About

Looping takes most of the work out of diabetes. What it leaves behind is a mountain of numbers, and one question: *why was today like that?*

Diaberry is a calm diary for people with type 1 diabetes who use a looping app (Trio, Loop or AndroidAPS). It turns the numbers your loop already records into a diary of every day, patterns that show what to try next, and a summary to print for your appointments. It runs on a server only you control.

This template runs Diaberry as one service with one volume. Press Deploy and give it a couple of minutes. Then open the service's address and Diaberry asks for a **setup code**. The code stops a stranger from setting up your Diaberry before you do. It is in your Railway project: click the Diaberry service, then **Variables**, and copy `SETUP_CODE`.

Paste it, answer a few questions, and create a passkey. Setup needs a computer, not a phone. Your diary lives on the volume in your own Railway project, and nothing leaves it unless you share a link. When setup is done, Diaberry shows what to enter in your loop app so it can start sending your numbers.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| Diaberry | `ghcr.io/diaberry/diaberry:stable` | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `PORT` | 8080 | The port Diaberry listens on, where Railway sends visitors. Leave it as 8080 |
| `HTTP_PORT` | 8080 | The port of Diaberry's built-in web server. Keep it the same as PORT, 8080 |
| `APP_ORIGIN` | - | The address you open Diaberry at, starting with https://. Your passkey only works at this address. It is filled in for you, so leave it as it is. |
| `SETUP_CODE` | - | Setup code for first-time install |
| `SECRET_KEY_BASE` | (secret) | Diaberry's master secret. It is made for you and locks your diary's private details. Never share or change it: without it your diary and your backups cannot be opened. |
| `WEB_CONCURRENCY` | 1 | How many web processes Diaberry runs. Leave it as it is, because one is plenty for one person. |
| `RAILS_MAX_THREADS` | 5 | How many requests Diaberry handles at once. Leave it as it is. |
| `SOLID_QUEUE_IN_PUMA` | true | Runs Diaberry's background jobs, such as the nightly backup, inside the same service, so nothing else is needed. Leave it as true. |

## Configuration

- **Healthcheck:** `/up`
- **Networking:** Public domain with automatic HTTPS
- **Volume:** `/rails/storage`

**Category:** Other

[View on Railway →](https://railway.com/deploy/diaberry)
