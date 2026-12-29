# News, Announcements & Promotions

Slug endpoints also accept the record id, and each call increases `views`.

## List news

```
GET /api/user/news
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| page | query | No | Default 1 |
| limit | query | No | Default 10, max 100 |
| search | query | No | Title or summary |
| category | query | No |  |
| tag | query | No |  |
| is_featured | query | No | true / false |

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
        "title": "...",
        "slug": "sample-news",
        "summary": "Plain text",
        "image": "<path>",
        "image_alt": "",
        "image_url": "https://…",
        "author": "...",
        "category": "Market",
        "tags": [
          "btc"
        ],
        "is_featured": false,
        "published_at": "2026-12-29T10:36:14.413Z",
        "views": 10,
        "description": ""
      }
    ]
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 500 | Try again later |

## News categories

```
GET /api/user/news/categories
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": [
    "Market",
    "Product"
  ]
}
```

### Error responses

| HTTP | message |
|---|---|
| 500 | Try again later |

## News detail

```
GET /api/user/news/:slug
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| slug | path | Yes | Slug or id |

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "_id": "665f1c2e9a1b2c3d4e5f6a7b",
    "title": "...",
    "slug": "sample-news",
    "summary": "Plain text",
    "image": "<path>",
    "image_alt": "",
    "image_url": "https://…",
    "author": "...",
    "category": "Market",
    "tags": [
      "btc"
    ],
    "is_featured": false,
    "published_at": "2026-12-29T10:36:14.413Z",
    "views": 10,
    "description": "Full text (HTML removed)",
    "source_name": "",
    "source_url": "",
    "meta_title": "",
    "meta_description": "",
    "updatedAt": "2026-12-29T10:36:14.413Z"
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 404 | Data is not found |
| 500 | Try again later |

## List announcements

```
GET /api/user/announcements
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| page | query | No | Default 1 |
| limit | query | No | Default 10, max 100 |
| search | query | No | Title, summary or author |
| is_pinned | query | No | true / false |
| type | query | No | e.g. General, Maintenance, Listing |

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
        "title": "...",
        "slug": "sample",
        "summary": "...",
        "description": "Plain text",
        "image": "<path>",
        "image_alt": "",
        "image_url": "https://…",
        "author": "",
        "is_pinned": false,
        "published_at": "2026-12-29T10:36:14.413Z",
        "views": 5,
        "type": "General"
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

## Announcement detail

```
GET /api/user/announcements/:slug
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| slug | path | Yes | Slug or id |

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "_id": "665f1c2e9a1b2c3d4e5f6a7b",
    "title": "...",
    "slug": "sample",
    "summary": "...",
    "description": "Plain text",
    "image": "<path>",
    "image_alt": "",
    "image_url": "https://…",
    "author": "",
    "is_pinned": false,
    "published_at": "2026-12-29T10:36:14.413Z",
    "views": 5,
    "type": "General",
    "meta_title": "",
    "meta_description": ""
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 404 | Data is not found |
| 500 | Try again later |

## List promotions

```
GET /api/user/promotions
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| page | query | No | Default 1 |
| limit | query | No | Default 10, max 100 |
| search | query | No | Title, summary or author |
| is_pinned | query | No | true / false |
| window | query | No | active / ended / scheduled. Only currently running promotions are public, so ended and scheduled return nothing useful |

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
        "title": "...",
        "slug": "sample",
        "summary": "...",
        "description": "Plain text",
        "image": "<path>",
        "image_alt": "",
        "image_url": "https://…",
        "author": "",
        "is_pinned": false,
        "published_at": "2026-12-29T10:36:14.413Z",
        "views": 5,
        "cta_text": "Trade now",
        "cta_url": "/trade",
        "starts_at": null,
        "ends_at": null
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

## Promotion detail

```
GET /api/user/promotions/:slug
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| slug | path | Yes | Slug or id |

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "_id": "665f1c2e9a1b2c3d4e5f6a7b",
    "title": "...",
    "slug": "sample",
    "summary": "...",
    "description": "Plain text",
    "image": "<path>",
    "image_alt": "",
    "image_url": "https://…",
    "author": "",
    "is_pinned": false,
    "published_at": "2026-12-29T10:36:14.413Z",
    "views": 5,
    "cta_text": "Trade now",
    "cta_url": "/trade",
    "starts_at": null,
    "ends_at": null,
    "meta_title": "",
    "meta_description": ""
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 404 | Data is not found |
| 500 | Try again later |

