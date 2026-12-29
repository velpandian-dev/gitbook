# Support & Site Content

## Contact us

```
POST /api/user/contact-us
```

**Rate limit:** 60 requests / min per IP

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| firstname | body | Yes |  |
| lastname | body | Yes |  |
| email | body | Yes |  |
| message | body | Yes |  |
| agree | body | Yes | Must be true |

### Request body

```json
{
  "firstname": "John",
  "lastname": "Doe",
  "email": "john@gmail.com",
  "message": "I need help",
  "agree": true
}
```

### Success response (201)

```json
{
  "status": true,
  "message": "Thanks for reaching out! Your message has been sent successfully.",
  "data": null
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Please agree to the terms and conditions to send message. |
| 400 | You already have a pending contact request. Please wait until it is resolved before submitting a new one. |
| 500 | Try again later |

## FAQs

```
GET /api/user/faqs
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": [
    {
      "_id": "665f1c2e9a1b2c3d4e5f6a7b",
      "question": "How do I deposit?",
      "content": "...",
      "index_position": 1
    }
  ]
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Data is not found |
| 500 | Try again later |

## Privacy policy

```
GET /api/user/privacy-policy
```

If both `content` and `pdfUrl` are empty strings, `data` is `[]`.

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "_id": "665f1c2e9a1b2c3d4e5f6a7b",
    "title": "Privacy Policy",
    "content": "...",
    "pdfUrl": "",
    "note": ""
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Data is not found |
| 500 | Try again later |

## Terms of use

```
GET /api/user/terms-of-use/common
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "_id": "665f1c2e9a1b2c3d4e5f6a7b",
    "title": "Terms of Use",
    "content": "..."
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Data is not found |
| 500 | Try again later |

## Terms by type

```
GET /api/user/terms/:type
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| type | path | Yes | Terms type as configured by admin |

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "_id": "665f1c2e9a1b2c3d4e5f6a7b",
    "title": "...",
    "content": "...",
    "type": "<type>"
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Data is not found |
| 500 | Try again later |

## About us

```
GET /api/user/about-us
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": [
    {
      "_id": "665f1c2e9a1b2c3d4e5f6a7b",
      "title": "About",
      "subtitle": "...",
      "content": "..."
    }
  ]
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | common.nodata |
| 500 | Try again later |

## General site settings

```
GET /api/user/general-setting
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "_id": "665f1c2e9a1b2c3d4e5f6a7b",
    "title": "...",
    "content": "...",
    "copyright_text": "...",
    "logo": "<path>",
    "favicon": "<path>",
    "facebook_url": "https://…",
    "linkedIn_url": "https://…",
    "x_url": "https://…",
    "instagram_url": "https://…",
    "telegram_url": "https://…"
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 404 | Data is not found |
| 500 | Try again later |

