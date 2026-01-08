# Cryptocurrency Price Tracker

![Python Version](https://img.shields.io/badge/python-3.x-blue.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)
![CoinGecko API](https://img.shields.io/badge/API-CoinGecko-brightgreen.svg)

A real-time cryptocurrency price monitoring application built with Python that allows users to track crypto prices and receive alerts when target prices are reached.

## Overview

The Cryptocurrency Price Tracker is a command-line application that leverages the CoinGecko API to provide real-time price information for various cryptocurrencies. Users can set custom price alerts and receive notifications when their chosen cryptocurrency reaches the specified target price. The application continuously monitors prices at one-minute intervals, making it ideal for traders and crypto enthusiasts who want to stay informed about market movements.

## Features

- **Real-Time Price Tracking**: Fetch up-to-date cryptocurrency prices using the CoinGecko API
- **Price Alert System**: Set custom price targets and receive instant notifications
- **Multi-Currency Support**: Track any cryptocurrency available on CoinGecko (Bitcoin, Ethereum, and thousands more)
- **Continuous Monitoring**: Automatic price checks every 60 seconds
- **Simple CLI Interface**: Easy-to-use command-line interface for quick setup
- **No API Key Required**: Uses CoinGecko's free public API

## Project Structure

The project is organized into four main components:

```
Crypto-API/
├── main.py              # Main application entry point
├── crypto_api.py        # CoinGecko API integration
├── alert_system.py      # Price alert logic
├── user_interface.py    # User input handling
└── README.md            # Project documentation
```

### Modules

- **`crypto_api.py`**: Handles HTTP requests to the CoinGecko API to fetch real-time cryptocurrency prices
- **`alert_system.py`**: Manages price alert logic by comparing current prices against user-defined targets
- **`user_interface.py`**: Provides functions for collecting user input (cryptocurrency selection and target price)
- **`main.py`**: Integrates all modules and runs the main application loop

## Prerequisites

Before running the application, ensure you have:

- **Python 3.x** or higher installed on your system
- **Internet connection** for API access
- **requests** library for HTTP requests

## Installation

Follow these steps to set up the Cryptocurrency Price Tracker:

1. **Clone the repository**:
   ```bash
   git clone https://github.com/httpEduardo/Crypto-API.git
   cd Crypto-API
   ```

2. **Install required dependencies**:
   ```bash
   pip install requests
   ```
   
   Or if you're using Python 3:
   ```bash
   pip3 install requests
   ```

3. **Verify installation**:
   ```bash
   python --version
   # Should display Python 3.x or higher
   ```

## Configuration

This application uses the CoinGecko public API, which does not require an API key for basic usage. No additional configuration is needed.

**API Endpoint Used**: `https://api.coingecko.com/api/v3/simple/price`

**Note**: The free tier of CoinGecko API has rate limits. This application checks prices every 60 seconds, which is well within the free tier limits.

## Usage

### Running the Application

1. **Start the tracker**:
   ```bash
   python main.py
   ```
   
   Or with Python 3:
   ```bash
   python3 main.py
   ```

2. **Follow the prompts**:
   - Enter the cryptocurrency ID (e.g., `bitcoin`, `ethereum`, `cardano`)
   - Set your target alert price in USD

3. **Monitor prices**:
   - The application will display the current price every minute
   - When the price reaches or falls below your target, you'll receive an alert
   - Press `Ctrl+C` to stop the application at any time

### Example Session

```
$ python3 main.py
Enter the cryptocurrency ID (e.g., 'bitcoin', 'ethereum'): bitcoin
Set a price alert (USD): 45000
Current bitcoin price: USD 46250.50
Current bitcoin price: USD 46180.25
Current bitcoin price: USD 45890.75
Current bitcoin price: USD 44950.00
Alert! bitcoin has reached the target price of USD 45000.0.
```

### Finding Cryptocurrency IDs

To find the correct cryptocurrency ID for use with this application:

1. Visit [CoinGecko](https://www.coingecko.com/)
2. Search for your cryptocurrency
3. The ID is in the URL (e.g., `https://www.coingecko.com/en/coins/bitcoin` → ID is `bitcoin`)

Common cryptocurrency IDs:
- Bitcoin: `bitcoin`
- Ethereum: `ethereum`
- Cardano: `cardano`
- Binance Coin: `binancecoin`
- Solana: `solana`
- Ripple: `ripple`

## Module Details

### crypto_api.py

Handles all interactions with the CoinGecko API.

**Key Function**:
- `get_crypto_price(crypto_id)`: Fetches the current USD price for the specified cryptocurrency

### alert_system.py

Implements the price alert logic.

**Key Function**:
- `check_price_alert(crypto_price, alert_price)`: Returns `True` when the current price is at or below the target price

### user_interface.py

Manages user input and interaction.

**Key Functions**:
- `get_user_crypto_choice()`: Prompts the user to enter a cryptocurrency ID
- `get_user_alert_price()`: Prompts the user to set a target price in USD

### main.py

The main application controller that orchestrates all components.

**Functionality**:
- Collects user input for cryptocurrency and target price
- Continuously monitors cryptocurrency prices
- Triggers alerts when target prices are reached
- Updates price information every 60 seconds

## License

This project is distributed under the MIT License. You are free to use, modify, and distribute this software in accordance with the terms of the MIT License.

---

**Disclaimer**: This application is for informational purposes only. Cryptocurrency markets are highly volatile. Always conduct your own research before making investment decisions.
