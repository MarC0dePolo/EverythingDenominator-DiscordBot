# EverythingDenominator Discord Bot

A Discord bot that prices any asset in any other asset.

Why only look at charts in USD? Plot Bitcoin in Ethereum, a stock in Bitcoin, or whatever else Yahoo Finance knows. The bot replies with a candlestick chart.

## Examples

Bitcoin priced in Ethereum:

```
$plot -c BTC-USD/c ETH-USD/c 1y 1wk
```

![BTC-USD priced in ETH-USD](docs/btc-eth.png)

Ethereum priced in Bitcoin:

```
$plot -c ETH-USD/c BTC-USD/c 1y 1wk
```

![ETH-USD priced in BTC-USD](docs/eth-btc.png)

The example charts cover January 2023 to January 2024.

## Commands

| Command | What it does |
| --- | --- |
| `$plot -c [ticker1]/[type] [ticker2]/[type] [period] [interval]` | Chart of ticker1 priced in ticker2 |
| `$plot -n [ticker] / [period] [interval]` | Normal chart of one ticker |
| `$help` | Shows the help text |

More examples:

```
$plot -c MSTR/s BTC-USD/c 1y 1wk
$plot -n BTC-USD / 1y 1wk
```

**Types**

- `c` for crypto, which trades every day
- `s` for stocks and other assets that close on weekends

**Periods:** `1d` `5d` `1mo` `6mo` `1y` `2y` `5y` `10y` `ytd` `max`

**Intervals:** `1m` `2m` `5m` `15m` `30m` `90m` `1h` `1d` `5d` `1wk` `1mo` `3mo`

Ticker symbols are listed on [Yahoo Finance](https://finance.yahoo.com/). Yahoo only provides short intervals like `1m` for recent data.

## Setup

1. Create a bot in the [Discord Developer Portal](https://discord.com/developers/applications).
2. Enable **Message Content Intent** in the bot settings.
3. Copy the bot token and invite the bot to your server.
4. Clone the repo and install the dependencies:

   ```bash
   git clone https://github.com/MarC0dePolo/EverythingDenominator-DiscordBot.git
   cd EverythingDenominator-DiscordBot
   pip install -r requirements.txt six
   ```

5. Create `discordBot/mytoken.py` with your token:

   ```python
   TOKEN = "your_token"
   ```

   Keep this file private. Never commit it.

6. Start the bot:

   ```bash
   cd discordBot
   python main.py
   ```

## Built with

[discord.py](https://github.com/Rapptz/discord.py), [yfinance](https://github.com/ranaroussi/yfinance), [mplfinance](https://github.com/matplotlib/mplfinance) and [pandas](https://pandas.pydata.org/).
