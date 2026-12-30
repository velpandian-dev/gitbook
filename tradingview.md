# TradingView datafeed

These return the raw TradingView format, without the `status / message / data` envelope.

## Datafeed config

```
GET https://api.syndexs.com/api/tradebot/tv/config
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
GET https://api.syndexs.com/api/tradebot/tv/time
```

Plain text, Unix seconds.

### Success response (200)

```
1798530780
```

## Symbol info

```
GET https://api.syndexs.com/api/tradebot/tv/symbols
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
GET https://api.syndexs.com/api/tradebot/tv/search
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
GET https://api.syndexs.com/api/tradebot/tv/history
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
GET https://api.syndexs.com/api/tradebot/tv/orderbook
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
