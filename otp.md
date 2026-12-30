# OTP Verification

These steps need the temporary token returned by [Login](account.md#login) or [Forgot password](account.md#forgot-password). No user session token is needed.

{% hint style="info" %}
Request bodies, the way to send the temporary token, and response samples for these endpoints are not yet documented.
{% endhint %}

| Method | Path | Purpose | OTP strike check |
|---|---|---|---|
| POST | `/api/user/login/otp-verify` | Complete the login OTP step | Yes |
| GET | `/api/user/login/send-otp` | Resend the login OTP | No |
| POST | `/api/user/forgot-password-verify` | Verify the forgot-password OTP | Yes |
| POST | `/api/user/forgot-password-change` | Set a new password after OTP verification | No |
| POST | `/api/user/otp-verify` | Generic OTP verification | Yes |
| POST | `/api/user/email-gauth-verify` | Verify email OTP and Google 2FA code | Yes |

## Flows

**Login:** `POST /api/user/login` → `POST /api/user/login/otp-verify`

**Forgot password:** `POST /api/user/forgot-password` → `POST /api/user/forgot-password-verify` → `POST /api/user/forgot-password-change`
