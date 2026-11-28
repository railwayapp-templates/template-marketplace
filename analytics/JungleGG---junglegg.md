# Deploy JungleGG on Railway

League of Legends jungle stats, builds and matchup tracker

[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/deploy/junglegg)

## About

JungleGG is a League of Legends analytics platform focused on jungle players. The project provides detailed statistics and insights to help players improve their decision-making, champion selection and gameplay strategies.

Users can analyze champion performance, pick and ban trends, matchup information, recommended runes, item builds and jungle routes through a simple and intuitive interface.

This Railway template deploys JungleGG with all required services and environment variables already configured.

The application uses Riot Games data and can be customized according to the desired collection frequency, limits and deployment requirements.

After deployment, users only need to configure their Riot API Key and environment variables to start collecting and displaying statistics.

## What gets deployed

| Service | Source | Type |
|---------|--------|------|
| web | [Miguel-Wanzeler/JungleGG](https://github.com/Miguel-Wanzeler/JungleGG) | Web service |

## Environment variables

| Variable | Default | Description |
| --------- | ------- | ----------- |
| `RIOT_API_KEY` | (secret) | Riot Games API key used to collect League of Legends match and champion data. |
| `ALLOWED_HOSTS` | - | List of domains allowed to access the application. Separate multiple domains with commas. |
| `COLETOR_LIMITE` | - | Maximum number of matches collected during each data collection cycle. |
| `COLETOR_AUTOMATICO` | - | Enable or disable automatic background data collection. Use true or false. |
| `COLETOR_INTERVALO_MINUTOS` | - | Time interval in minutes between automatic data collection executions. |

## Configuration

- **Start command:** `uvicorn main:app --app-dir backend --host 0.0.0.0 --port $PORT`
- **Networking:** Public domain with automatic HTTPS

**Category:** Analytics · **Languages:** Python, CSS, JavaScript, HTML, Procfile

[View on Railway →](https://railway.com/deploy/junglegg)
