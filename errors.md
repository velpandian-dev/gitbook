# Errors & Rate Limits

| HTTP | Meaning |
|---|---|
| 400 | Validation failed or business rule not met |
| 401 | Wrong credentials or account not allowed |
| 403 | Blocked, unverified account or form guard rejection |
| 404 | Not found |
| 409 | Already exists or already done |
| 413 | Body or file too large |
| 429 | Rate limit or OTP lock |
| 500 | Server error |

## Validation error

```json
{ "success": false, "message": "Enter a valid email", "data": null }
```

## Rate limit

```json
{ "success": false, "message": "Too many requests. Please wait and try again.", "data": null }
```

| Group | Default limit per IP |
|---|---|
| General | 300 / 2 min |
| Authentication | 60 / min |
| OTP | 10 / min |
| Chatbot | 15 / min |

Limits can be changed by server configuration.
