# Account & Authentication

Public endpoints used before a user has a session token.

## Get form token

```
GET /api/user/form-token
```

Token needed by register and login when the form guard is enabled. Submit the form at least 2 seconds and at most 30 minutes after getting it.

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Request completed successfully",
  "data": {
    "formToken": "<token>"
  }
}
```

## Register

```
POST /api/user/register
```

Creates an unverified account and emails a 6-digit OTP.

**Rate limit:** 60 requests / min per IP

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| firstname | body | Yes | Letters only, 3–30 |
| lastname | body | Yes | Letters only, 1–20 |
| email | body | Yes | Gmail, Yahoo, iCloud, Outlook/Hotmail/Live or Proton |
| password | body | Yes | 6–20 chars: upper, lower, number, symbol (@ $ ! % * ? &) |
| referralCode | body | No | Format XNAP-XXXXXXXX |
| formToken | body | Conditional | From form-token |
| website | body | No | Honeypot: leave empty or omit |

### Request body

```json
{
  "firstname": "John",
  "lastname": "Doe",
  "email": "john@gmail.com",
  "password": "Passw0rd@1",
  "formToken": "<token>"
}
```

### Success response (200)

```json
{
  "status": true,
  "message": "OTP has been send successfully",
  "data": null,
  "isMobile": false
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Validation message(s), comma separated |
| 400 | Invalid referral code |
| 403 | You have already registered. Please log in to complete your email verification. |
| 403 | Request failed. Please try again. (form guard) |
| 409 | Email already exists |
| 500 | Try again later |

## Verify registration OTP

```
POST /api/user/account/email-otp-verify
```

**Rate limit:** 10 requests / min per IP

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| email | body | Yes |  |
| code | body | Yes | 6 digits |

### Request body

```json
{
  "email": "john@gmail.com",
  "code": "123456"
}
```

### Success response (200)

```json
{
  "status": true,
  "message": "Email is successfully verified",
  "data": null
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | OTP is incorrect |
| 400 | OTP is expired |
| 409 | Email is already verified |
| 429 | Too many failed attempts. OTP locked for N more minute(s). |
| 500 | Try again later |

## Resend registration OTP

```
POST /api/user/account/resend-email-otp
```

A new OTP is sent only after the previous one has expired.

**Rate limit:** 10 requests / min per IP

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| email | body | Yes |  |

### Request body

```json
{
  "email": "john@gmail.com"
}
```

### Success response (200)

```json
{
  "status": true,
  "message": "OTP has been send successfully",
  "data": null
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | OTP is not sent or still valid |
| 404 | OTP not found |
| 409 | Email is already verified |
| 500 | Try again later |

## Login

```
POST /api/user/login
```

**Rate limit:** 60 requests / min per IP

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| email | body | Yes |  |
| password | body | Yes |  |
| formToken | body | Conditional | From form-token |
| website | body | No | Honeypot: leave empty or omit |

### Request body

```json
{
  "email": "john@gmail.com",
  "password": "Passw0rd@1",
  "formToken": "<token>"
}
```

There are two success shapes. With no second factor (`auth_type` 0) you get the response below. With `auth_type` 1 (email OTP) or 2 (Google 2FA) an OTP is emailed and you get:

```json
{
  "status": true,
  "message": "OTP has been send successfully",
  "data": {
    "token": "<jwt>",
    "auth_type": 2,
    "otp_expires_in": 300,
    "g2fa_reset_pending": false,
    "g2fa_reset_request": null
  }
}
```

The OTP verification step needs that token, so it is outside this public reference.

### Success response (200)

```json
{
  "status": true,
  "message": "Login successful",
  "data": {
    "token": "<jwt>",
    "auth_type": 0
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 401 | Incorrect email or password. Please try again. |
| 401 | You are blocked from admin |
| 401 | You are suspended from admin |
| 401 | Your account has been deleted |
| 403 | You have already registered. Please log in to complete your email verification. |
| 403 | Your account is pending for OTP verification |
| 429 | You are suspended from server. Account locked for Ns. |
| 503 | OTP service temporarily unavailable. Please try again later |
| 500 | Try again later |

## Forgot password

```
POST /api/user/forgot-password
```

Emails an OTP and returns a temporary token for the next step (which requires that token).

**Rate limit:** 60 requests / min per IP

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| email | body | Yes |  |

### Request body

```json
{
  "email": "john@gmail.com"
}
```

### Success response (200)

```json
{
  "status": true,
  "message": "OTP has been send successfully",
  "data": {
    "token": "<temporary-jwt>"
  }
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Email address is not registered |
| 400 | OTP is not sent or still valid |
| 500 | Try again later |

## Google 2FA reset: requirements

```
GET /api/user/g2fa-reset-requirements
```

**Rate limit:** 300 requests / 2 min per IP (default)

### Success response (200)

```json
{
  "status": true,
  "message": "Data has been fetched successfully.",
  "data": {
    "reasons": [
      {
        "reason": 1,
        "label": "Lost my phone"
      },
      {
        "reason": 2,
        "label": "Changed / reset my phone"
      },
      {
        "reason": 3,
        "label": "Deleted the authenticator app"
      },
      {
        "reason": 4,
        "label": "Other"
      }
    ],
    "documents": [
      {
        "field": "id_front_image",
        "label": "Government ID - front (same ID used for KYC)",
        "required": true
      },
      {
        "field": "id_back_image",
        "label": "Government ID - back",
        "required": true
      },
      {
        "field": "selfie_image",
        "label": "Selfie holding your ID and a handwritten note with today's date and \"2FA reset\"",
        "required": true
      },
      {
        "field": "ownership_proof_image",
        "label": "Screenshot of a recent deposit/withdrawal on this platform",
        "required": false
      }
    ],
    "text_fields": [
      {
        "field": "email",
        "required": true
      },
      {
        "field": "password",
        "required": true
      },
      {
        "field": "reason",
        "required": true
      },
      {
        "field": "reason_details",
        "required": false,
        "note": "Required when reason is 4 (Other)"
      },
      {
        "field": "last_txid",
        "required": false,
        "note": "Transaction hash of your last deposit/withdrawal"
      }
    ]
  }
}
```

## Google 2FA reset: submit request

```
POST /api/user/g2fa-reset-request
```

Content type: `multipart/form-data`. No token, but the account password is checked.

**Rate limit:** 60 requests / min per IP

### Parameters

| Name | In | Required | Description |
|---|---|---|---|
| email | form | Yes |  |
| password | form | Yes |  |
| reason | form | Yes | 1–4 |
| reason_details | form | If reason=4 | Max 500 chars |
| last_txid | form | No |  |
| id_front_image | file | Yes |  |
| id_back_image | file | Yes |  |
| selfie_image | file | Yes |  |
| ownership_proof_image | file | No |  |

### Success response (200)

```json
{
  "status": true,
  "message": "Your request has been submitted. Our team will review your documents and email you the outcome.",
  "data": null
}
```

### Error responses

| HTTP | message |
|---|---|
| 400 | Some required fields are missing! |
| 400 | ID front, ID back and a selfie holding your ID and note are required |
| 400 | Google Two-Factor Authentication (2FA) Not Enabled |
| 400 | You already have a pending Google 2FA reset request. Please wait for it to be reviewed. |
| 401 | Incorrect email or password. Please try again. |
| 401 | Your not authorized  |
| 429 | OTP/attempt lock |
| 500 | Try again later |

