---
layout: default
title: Troubleshooting
parent: Sessions and tokens
nav_order: 5
---

# Troubleshooting
{: .no_toc }

Users signed out too soon, and scripts answered 401
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: start from what the user or the script sees.

---

## Users are signed out too soon

| When it happens | Why | What to do |
|---|---|---|
| After every restart | `ACCESS_TOKEN_SECRET` is not set, so each start makes a new key | [Set it](signing-key.html#setting-it) |
| After a night or a weekend | The browser was idle longer than the refresh token lasts | Raise [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) |
| Now and then, with several controller nodes | The nodes do not have the same `ACCESS_TOKEN_SECRET` | Give them all the same one |
| Right after changing the password | A new password ends every session, this one included | Nothing: sign in with the new one |
| Within seconds or minutes of each sign-in | An expiration without a unit, read as milliseconds | Write `30m` or `24h`, not a number alone |

---

## A script is answered 401

The token is not accepted. Check these in turn:

1. **It expired, or was ended.** It is then no longer on the user's **API tokens** tab: make a new one.
2. **The user changed their password, or was blocked.** Either one ends all of their API tokens.
3. **`ACCESS_TOKEN_SECRET` changed**, or is not set and the app was restarted. The tab may still list the token.
4. **The header is wrong.** It is `Authorization: Bearer <token>`, on one line.

---

## Making a token is refused

| Message | Why |
|---|---|
| `Your role does not allow API tokens` | None of the user's roles gives `allowApiTokens`, or one of them sets it to `false` |
| `Sign in again to make an API token: your last sign-in is too long ago` | An SSO user has not confirmed at the provider in the last 10 minutes. Logging out and in is not enough: use **New token** on the profile, which asks the provider for the sign-in again |
| `An API token cannot make another API token` | The request was sent with an API token, or with a [JWT provider](../authentication/jwt.html)'s token, instead of a session |

---

## The answer is 429

Too many sign-ins failed, or too many sign-in requests came from one address: the account or the address is held back for a while. The limits are described in [Hardening](../security/hardening.html).
