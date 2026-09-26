# Crypto Price Alerts

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)

A command-line cryptocurrency price monitor. It retrieves a selected coin's current price from CoinGecko and checks it against a target price once per minute.

## Run locally

Install the HTTP dependency and start the application:

```bash
pip install requests
python main.py
```

Choose a CoinGecko coin ID and a target price when prompted. The monitor stops and prints an alert when the target is reached. An internet connection is required.
