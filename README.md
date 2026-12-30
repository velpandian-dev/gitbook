# Syndexs Tradebot API

Public market data over REST and Socket.IO. No API key or login is needed.

**Base URL:** `https://api.syndexs.com`

## What you can get

| You need | Use |
|---|---|
| Latest price and 24h statistics | [`GET /api/tradebot/user/stats/:symbol`](market-data.md) |
| Candles (OHLCV) | [`GET /api/tradebot/user/candles`](market-data.md) |
| Order book | [`GET /api/tradebot/tv/orderbook`](tradingview.md) |
| TradingView chart datafeed | [TradingView Datafeed](tradingview.md) |
| Live trades, candles, stats and order book | [WebSocket (Socket.IO)](websocket.md) |

## Quickstart

```bash
curl "https://api.syndexs.com/api/tradebot/user/stats/XNAPUSDT"
curl "https://api.syndexs.com/api/tradebot/user/candles?symbol=XNAPUSDT&res=1&limit=100"
curl "https://api.syndexs.com/api/tradebot/tv/orderbook?symbol=XNAPUSDT"
```

## Response format

The market data endpoints return this envelope:

```json
{ "status": true, "message": "Stats fetched successfully", "data": {} }
```

TradingView endpoints return the raw TradingView format.

{% hint style="warning" %}
Requests with an empty or automation-tool User-Agent may be dropped without a response. Send your application's normal User-Agent.
{% endhint %}

Example values are illustrative.
