# AI-Khan-Bot

A trading bot I built for myself. It takes RSI and EMA crossover signals from TradingView, places the order on Binance.US and sends me a Telegram message with the result.

![Workflow](./workflow.png)

## How it works

1. A Pine Script strategy on TradingView sends a webhook alert for a buy or sell.
2. ngrok passes the alert to my own n8n instance.
3. n8n checks that the action is `buy` or `sell` and rejects anything else.
4. A code step builds the order and signs it with HMAC-SHA256.
5. n8n sends the order to `api.binance.us`.
6. Telegram confirms the trade or tells me the signal was rejected.

It watches BTCUSDT, ETHUSDT, SOLUSDT and XRPUSDT.

## Setup

Set `BINANCE_API_SECRET` as an environment variable before running it.

It isn't running at the moment. It's a personal project and not financial advice.
