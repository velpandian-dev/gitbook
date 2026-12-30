# Market Data Quickstart

No API key or login is needed. Replace `<your-api-domain>` with the API host.

| You need | Use | Notes |
|---|---|---|
| Trading pairs | `GET /api/spot/user/pairs-public` | Paginated |
| Latest price | `GET /api/tradebot/user/stats/:symbol` | Read `data.live_price`; one symbol per call |
| Order book | `GET /api/tradebot/tv/orderbook?symbol=` | |
| Recent trades | Socket.IO event `tradebot:trade` | Live stream only |
| 24-hour statistics | `GET /api/tradebot/user/stats/:symbol` | High, low, open, change, volume |
| Candlesticks | `GET /api/tradebot/user/candles` | Or `/api/tradebot/tv/history` |

```bash
BASE=https://<your-api-domain>

curl "$BASE/api/spot/user/pairs-public?page=1&limit=10"
curl "$BASE/api/tradebot/user/stats/XNAPUSDT"
curl "$BASE/api/tradebot/tv/orderbook?symbol=XNAPUSDT"
curl "$BASE/api/tradebot/user/candles?symbol=XNAPUSDT&res=1&limit=100"
```

See [Markets](markets.md) for parameters and responses, and [WebSocket](websocket.md) for live updates.
