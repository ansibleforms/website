---
layout: default
title: Ending them early
parent: Sessions and tokens
nav_order: 3
---

# Ending them early
{: .no_toc }

Sign a user out, revoke a token, or end every session at once
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: a token normally ends when it expires. These events end it at once, on every app node.

---

## What ends them early

Each event ends one sign-in, one API token, or everything the user has:

| Event | What ends |
|-------|-----------|
| **Logout** | That sign-in only: its access token and its refresh token. The user's other browsers and API tokens go on |
| A password change, by the user or by an admin | Every session and API token of the user, on every device |
| A user's **Allow sign-in** switch turned off, or a local user deleted | Every session and API token of the user |
| **End sessions** on the page of an [external user](../users-and-groups/external.html) (LDAP or SSO) | Every session and API token of the user; they can sign in again unless blocked |
| **Revoke** on an API token | That one API token |

A token of a [JWT Authentication](../authentication/jwt.html) provider is not one of AnsibleForms: neither **End sessions** nor a revoke ends it. Turning the user's **Allow sign-in** off refuses it within 30 seconds; otherwise it lasts until the provider's own expiry.

---

## Which one to use

Pick the smallest one that does the job:

| Situation | What to do |
|---|---|
| A user left a browser open somewhere | An LDAP or SSO user: **End sessions**. A local user: set a new password, on their page |
| A user leaves the company | Turn **Allow sign-in** off: see [Blocking a sign-in](../users-and-groups/blocking-a-sign-in.html) |
| An API token leaked | **Revoke** it, on the user's **API tokens** tab, and make a new one |
| You do not know what leaked | [End every session at once](#ending-every-session-at-once) |

Only an admin can do this to an account that the admin role names: see [Accounts that grant admin](../users-and-groups/admin-accounts.html).

---

## From a script

A script ends its own API token by signing out with it, for example at the end of a pipeline:

```bash
curl -X POST -H "Authorization: Bearer $TOKEN" https://af.example.com/api/v2/auth/logout
```

An admin's script lists and revokes the tokens of a user, or ends their sessions, with these calls:

| Call | What it does |
|---|---|
| `GET /api/v2/user/<id>/tokens` | Lists the API tokens of a local user, each with its `sid` |
| `DELETE /api/v2/user/<id>/tokens/<sid>` | Revokes one of them |
| `GET /api/v2/directory/users/<source>/<name>/tokens` | The same list for an external user, with `ldap`, `azuread` or `oidc` as source |
| `DELETE /api/v2/directory/users/<source>/<name>/tokens/<sid>` | Revokes one of them |
| `POST /api/v2/directory/users/<source>/<name>/end-sessions` | Ends every session and API token of an external user |

---

## Ending every session at once

Changing [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) ends every session and every API token of the instance at the next start. Everyone signs in again, and every script needs a new API token. See [The signing key](signing-key.html).
