# WebSocket (Socket.IO)

Real-time market data for guests. No login is needed.

| Setting | Value |
|---|---|
| Protocol | Socket.IO (a plain WebSocket client will not work) |
| URL | Same host as the REST API |
| Namespace | `/` (default) |
| Authentication | Send no `token` in `auth` or `query` |

A guest socket receives market data only. Personal rooms, notifications and ticket / P2P chat are not available.

## Connect

```js
import { io } from "socket.io-client";

const socket = io("https://<your-api-domain>");

socket.on("connect", () => {
  socket.emit("tradebot:subscribe", { symbol: "XNAPUSDT", snapshot: true });
});

socket.on("tradebot:trade", (data) => console.log("trade", data));
socket.on("tradebot:candle", (data) => console.log("candle", data));
socket.on("tradebot:stats", (data) => console.log("stats", data));
socket.on("tradebot:orderbook", ({ pair, result }) => console.log(pair, result));
```

## Client to server

| Event | Payload | Ack | Description |
|---|---|---|---|
| `ping` | none | No | Liveness check; the server replies with `pong` |
| `tradebot:subscribe` | `{ symbol?, snapshot?, replay? }` | Supported | Subscribe to one symbol. Omit `symbol` or send `*` for all |
| `tradebot:unsubscribe` | `{ symbol? }` | Supported | Unsubscribe |

## Server to client

| Event | Payload | Description |
|---|---|---|
| `pong` | `{ "active": true }` | Reply to `ping` |
| `tradebot:trade` | Trade | Live trade |
| `tradebot:candle` | Candles | Candle update |
| `tradebot:stats` | Stats | Symbol statistics update |
| `tradebot:orderbook` | `{ pair, result }` | Order book update, TradingView-friendly shape |
| `tradebot:reset` | Reset | Symbol data was cleared; discard your local copy |
| `tradebot:snapshot` | Snapshot | Catch-up data after subscribing, if enabled |

## Keep-alive

```js
socket.emit("ping");
socket.on("pong", ({ active }) => console.log(active));
```
