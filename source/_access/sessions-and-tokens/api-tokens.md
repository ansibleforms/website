---
layout: default
title: API tokens
parent: Sessions and tokens
nav_order: 2
---

# API tokens
{: .no_toc }

Who may make one, how long it lives, and whose roles it has
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: decide which users may make API tokens, and keep an eye on them. How a user makes one is on [API token](../profile/api-token.html).

---

## Who may make one

Two [role options](../repositories/role-options.html) decide it. From 7.7.0 admins have `allowApiTokens` unless one of their roles turns it off; everyone else needs a role that gives it:

| Role option | What it allows |
|---|---|
| `allowApiTokens` | API tokens that live a number of days |
| `extendedTokenExpiration` | With it, also tokens that never expire |

Give them only to roles that need the API from scripts, such as a role for automation:

```yaml
controller_roles:
  - name: automation
    groups:
      - local/automation
    options:
      allowApiTokens: true
```

An admin cannot make a token for someone else: a token is always made by its own user. For a pipeline, make a local user of its own, with only the roles it needs, and sign in as that user to make the token.

---

## How long it lives

The user picks the days, up to [`API_TOKEN_MAX_DAYS`](../customization/security.html#env_API_TOKEN_MAX_DAYS) (`90` by default); a longer request is cut to it.

A token that never expires lives 50 years, and it can be ended like any other. Lowering `API_TOKEN_MAX_DAYS` does not shorten the tokens already made: revoke those that live too long.

---

## What protects its creation

An API token outlives the session it is made from, so making one asks more than being signed in:

| Rule | Why |
|---|---|
| A local or LDAP user types their password again; an SSO user signs in at the provider again, at most 10 minutes before | A browser left open cannot be turned into a token of months |
| An API token cannot make another one | A token cannot outlive itself |
| The token is shown once | AnsibleForms cannot show it again: a lost token is revoked, and a new one made |

---

## Whose roles it has

An API token acts as its user, with the roles that user has now, not those of the day it was made. A change reaches it within 30 seconds:

- **A role** changed in the app or in git.
- **A local user's groups**, as an admin sets them.
- **An LDAP or SSO user's groups**, as their last sign-in recorded them. A group changed in the directory reaches the token when the user signs in again.

What a script does with it is audited under the user's name. It is not asked to accept the [disclaimer](../disclaimer.html).

---

## Seeing who has one

The **API tokens** tab of a user's page, under **Settings > Access > Users**, lists their tokens with when each was created, expires and was last used. A token that has not been used for long is a good one to revoke, with **Revoke** in its row's menu.
