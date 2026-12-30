# Community, Asset Safety & Chatbot

## Community feed

```
GET /api/community/feed
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| page | query | No | Default 1 |
| limit | query | No | Default 10, max 100 |
| hashtag | query | No | With or without # |
| search | query | No | Title or content |

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "total": 1,
    "currentPage": 1,
    "totalPages": 1,
    "data": [
      {
        "_id": "665f1c2e9a1b2c3d4e5f6a7b",
        "author_type": "user",
        "author_id": "665f1c2e9a1b2c3d4e5f6a7b",
        "title": "...",
        "content": "...",
        "image": "",
        "image_url": "",
        "hashtags": [
          "#btc"
        ],
        "likes_count": 0,
        "comments_count": 0,
        "shares_count": 0,
        "reports_count": 0,
        "status": 1,
        "is_deleted": false,
        "createdAt": "2026-12-29T10:36:14.413Z",
        "updatedAt": "2026-12-29T10:36:14.413Z",
        "__v": 0,
        "is_followed_author": false,
        "author": {
          "type": "user",
          "id": "665f1c2e9a1b2c3d4e5f6a7b",
          "username": "john doe",
          "profile_image": ""
        },
        "is_liked_by_me": false
      }
    ]
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Validation message |
| 500 | Try again later |

## Protection fund & proof of reserves

```
GET /api/user/asset-safety
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "protection_fund": {
      "title": "...",
      "short_text": "...",
      "details": "...",
      "amount": 0,
      "currency": "USDT",
      "important_text": "..."
    },
    "proof_of_reserves": {
      "title": "...",
      "short_text": "...",
      "details": "...",
      "last_updated": "2026-12-29T10:36:14.413Z",
      "important_text": "...",
      "reserves": [
        {
          "asset": "BTC",
          "amount": 0,
          "report_url": ""
        }
      ]
    },
    "updated_at": "2026-12-29T10:36:14.413Z"
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 500 | Try again later |

## Ask the guide bot

{% hint style="warning" %}
The path and body of this endpoint are being confirmed. An alternative definition is `POST /api/chatbot/message` with a `message` field (max 2000 characters).
{% endhint %}

```
POST /api/chatbot/ask
```

This endpoint uses `success` instead of `status`.

**Rate limit:** 15 / min per IP (default), in addition to the general limit

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| question | body | Yes | Length-limited text |
| history | body | No | Array, max 20 items |

### Request body

```json
{
  "question": "How do I deposit?",
  "history": []
}
```

### Success response (200)

```json
{
  "success": true,
  "message": "OK",
  "data": {
    "answer": "...",
    "in_scope": true
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Validation message |
| 429 | You're asking too fast. Please wait a moment and try again. |
| 502 | Upstream AI error |
| 503 | AI service unavailable |

