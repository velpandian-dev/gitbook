# Markets

## Spot trading pairs

```
GET /api/spot/user/pairs-public
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| page | query | No | Default 1 |
| limit | query | No | Default PAGE_SIZE or 10 |

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "total": 1,
    "data": [
      {
        "_id": "665f1c2e9a1b2c3d4e5f6a7b",
        "slug": "<pair-slug>",
        "basecoin": "BTC",
        "quotecoin": "USDT",
        "basecoin_id": "665f1c2e9a1b2c3d4e5f6a7b",
        "quotecoin_id": "665f1c2e9a1b2c3d4e5f6a7b",
        "basecoin_image": "<path>",
        "quotecoin_image": "<path>",
        "live_price": 0,
        "own_pair": false,
        "maker_fee": 0,
        "taker_fee": 0,
        "min_buy_trade_amount": 0,
        "max_buy_trade_amount": 0,
        "min_sell_trade_amount": 0,
        "max_sell_trade_amount": 0,
        "is_limit_enable": true,
        "is_market_enable": true,
        "is_stop_limit_enable": false,
        "is_stop_market_enable": false,
        "is_active": true
      }
    ]
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 500 | Try again later |

## Candles

```
GET /api/tradebot/user/candles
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
GET /api/tradebot/user/stats/:symbol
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

# TradingView datafeed

These return the raw TradingView format, without the `status / message / data` envelope.

## Datafeed config

```
GET /api/tradebot/tv/config
```

### Success response (200)

```json
{
  "supported_resolutions": [
    "1",
    "5",
    "15",
    "60",
    "240",
    "1D"
  ],
  "supports_search": true,
  "supports_group_request": false,
  "supports_marks": false,
  "supports_time": true
}
```

## Server time

```
GET /api/tradebot/tv/time
```

Plain text, Unix seconds.

### Success response (200)

```
1798530780
```

## Symbol info

```
GET /api/tradebot/tv/symbols
```

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| symbol | query | Yes | May be prefixed, e.g. SIM:XNAPUSDT |

Unknown symbol (404): `{"s":"error","errmsg":"unknown symbol"}`

### Success response (200)

```json
{
  "name": "XNAPUSDT",
  "ticker": "XNAPUSDT",
  "description": "XNAPUSDT",
  "type": "crypto",
  "session": "24x7",
  "exchange": "SIM",
  "listed_exchange": "SIM",
  "timezone": "Etc/UTC",
  "minmov": 1,
  "pricescale": 1000000,
  "has_intraday": true,
  "has_daily": true,
  "supported_resolutions": [
    "1",
    "5",
    "15",
    "60",
    "240",
    "1D"
  ],
  "volume_precision": 4,
  "data_status": "streaming"
}
```

## Symbol search

```
GET /api/tradebot/tv/search
```

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| query | query | No | Max 30 results |

### Success response (200)

```json
[
  {
    "symbol": "XNAPUSDT",
    "full_name": "XNAPUSDT",
    "description": "",
    "exchange": "SIM",
    "type": "crypto"
  }
]
```

## Bar history

```
GET /api/tradebot/tv/history
```

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| symbol | query | Yes |  |
| resolution | query | Yes | 1, 5, 15, 60, 240, D, 1D |
| from | query | Yes | Unix seconds |
| to | query | Yes | Unix seconds |
| type | query | No | bid or ask; default trade price |

Also returns `{"s":"no_data"}`, or `{"s":"error","errmsg":"bad request"}`.

### Success response (200)

```json
{
  "s": "ok",
  "t": [
    1798530780
  ],
  "o": [
    0.394281
  ],
  "h": [
    0.394512
  ],
  "l": [
    0.394053
  ],
  "c": [
    0.394512
  ],
  "v": [
    548.2153
  ]
}
```

## Order book

```
GET /api/tradebot/tv/orderbook
```

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| symbol | query | Yes |  |

Unknown symbol (404) returns the same shape with empty `asks` and `bids`.

### Success response (200)

```json
{
  "pair": "xnapusdt",
  "result": {
    "lastUpdateId": 1798530780000,
    "asks": [
      [
        "0.394551",
        "120.500000"
      ]
    ],
    "bids": [
      [
        "0.394473",
        "118.200000"
      ]
    ]
  }
}
```

