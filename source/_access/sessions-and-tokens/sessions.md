---
layout: default
title: Browser sessions
parent: Sessions and tokens
nav_order: 1
---

# Browser sessions
{: .no_toc }

How a session stays alive, how long it lasts, and when a new role reaches it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: what happens between a sign-in and a sign-out.

---

## How a session works

A sign-in, with a password or through single sign-on, gives the browser two tokens:

| Token | What it is for | Lasts |
|---|---|---|
| Access token | Sent with every request | `30m` by default |
| Refresh token | Gets a new pair of tokens once the access token has expired | `24h` by default, and it works once |

1. The browser sends its access token with each request.
2. Once that token has expired, the browser asks for a new pair with its refresh token, and sends the request again. The user notices nothing.
3. The new refresh token lasts its full time again, so a session in use does not end.
4. A browser that stays away longer than the refresh token lasts goes back to the login page.

The tokens are kept in the browser's local storage: every tab shares the session, and closing the browser does not end it. **Logout** does.

---

## How long it lasts

Two settings decide it. A change saved in **Settings > System > Security**, on the **Tokens** tab (**General**, on the **Authentication** tab, up to 7.13), applies without a restart, to the tokens given from then on:

| Setting | Default | What it decides |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | How long an intercepted access token could be used, and how soon a new role reaches the user |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | How long an idle browser stays signed in |

Write the unit with the number: `15m`, `8h` or `7d`. A number alone is read as milliseconds.

For example, this signs a browser out after eight hours without use, so users sign in once each working day:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

A refresh token is forgotten after 30 days in any case, by the **Remove expired tokens** [system task](../jobs/system-tasks.html). A longer `ACCESS_TOKEN_REFRESH_EXPIRATION` therefore keeps an idle browser signed in for 30 days at most.

---

## When a change of roles reaches it

A session's roles and role options are worked out again each time the browser gets a new pair of tokens:

| What changed | When a signed-in user gets it |
|---|---|
| A role, in the app or in git | At the next new pair, so within `ACCESS_TOKEN_EXPIRATION` |
| A local user's groups | The same |
| The groups of an LDAP or SSO user, in their directory or provider | At their next sign-in, since the groups are read then |

A user who cannot wait logs out and signs in again. To take access away at once, [end their sessions](ending.html).
