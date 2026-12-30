# Tradebot Market Data

Candles and 24-hour statistics.

## Candles

```
GET https://api.syndexs.com/api/tradebot/user/candles
```

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| symbol | query | Yes | e.g. XNAPUSDT |
| res | query | No | 1 (default), 5, 15, 60, 240, 1440 |
| from | query | No | ms |
| to | query | No | ms |
| limit | query | No | Latest N candles; all if omitted |
| page | query | No | Used with limit |

### Success response (200)

```json
{
  "status": true,
  "message": "Candles fetched successfully",
  "data": [
    {
      "_id": "665f1c2e9a1b2c3d4e5f6a7b",
      "symbol": "XNAPUSDT",
      "res": 1,
      "t": 1798530780000,
      "o": 0.394281,
      "h": 0.394512,
      "l": 0.394053,
      "c": 0.394512,
      "v": 548.2153,
      "bid": {
        "o": 0.39428,
        "h": 0.394511,
        "l": 0.394052,
        "c": 0.394511
      },
      "ask": {
        "o": 0.394282,
        "h": 0.394513,
        "l": 0.394054,
        "c": 0.394513
      },
      "__v": 0
    }
  ]
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Invalid symbol. Use 3-20 characters: A-Z, 0-9, _ or - |
| 400 | Invalid resolution. Allowed: 1, 5, 15, 60, 240, 1440 |

## 24h statistics

```
GET https://api.syndexs.com/api/tradebot/user/stats/:symbol
```

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| symbol | path | Yes |  |

### Success response (200)

```json
{
  "status": true,
  "message": "Stats fetched successfully",
  "data": {
    "symbol": "XNAPUSDT",
    "basecoin_slug": "XNAP",
    "basecoin_name": "XNAP",
    "crypto_image": "<path>",
    "last24h": [
      {
        "_id": "buy",
        "count": 100,
        "volume": 5000
      },
      {
        "_id": "sell",
        "count": 90,
        "volume": 4500
      }
    ],
    "pair": {
      "_id": "665f1c2e9a1b2c3d4e5f6a7b",
      "symbol": "XNAPUSDT",
      "description": "",
      "decimals": 6,
      "startPrice": 0.3,
      "lastPrice": 0.39,
      "createdAt": "2026-12-29T10:36:14.413Z",
      "updatedAt": "2026-12-29T10:36:14.413Z",
      "__v": 0
    },
    "running": true,
    "live_price": 0.39,
    "change_24h": 1.2345,
    "high_24h": 0.4,
    "low_24h": 0.38,
    "open_24h": 0.385,
    "volume_24h": 9500,
    "quote_volume": 3700,
    "time": 1798530780000
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 404 | Symbol not found |
