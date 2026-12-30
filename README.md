# Syndexs Public API

Endpoints that can be called **without a user or admin session token**. Some [OTP steps](otp.md) need a temporary token.

* Market data: start with the [Quickstart](quickstart.md)
* Live updates: [WebSocket (Socket.IO)](websocket.md)

**Base URL:** `https://api.syndexs.com` (replace before publishing)

## Response format

```json
{ "status": true, "message": "Data has been fetched successfully.", "data": {} }
```

Validation errors, rate limits and server-level errors use `success` in place of `status`. The chatbot and TradingView endpoints differ; see their pages.

## Client requirements

{% hint style="warning" %}
Requests with an empty or automation-tool User-Agent may be **silently dropped** (no response at all), depending on the server's script detection settings. Send your application's normal User-Agent.
{% endhint %}

* Send JSON with `Content-Type: application/json`, except where `multipart/form-data` is stated.
* Do not send `x-client-platform: web`. It switches on encrypted request and response payloads used by the official web app.
* Dates are ISO 8601 (UTC). Candle times are Unix milliseconds; TradingView uses seconds.
* Example values are illustrative. Field names follow the server code.
