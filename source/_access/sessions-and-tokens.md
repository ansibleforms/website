---
layout: default
title: Sessions and tokens
nav_order: 5
has_children: true
has_toc: false
---

# Sessions and tokens
{: .no_toc }

How long a sign-in and an API token last, and what ends them early
{: .fs-6 .fw-300 }

---

For administrators: set how long users stay signed in, and know how to end a session or a token at once.

---

## What gives access

Everything that calls AnsibleForms shows a token, and there are three kinds:

| Token | Who uses it | How long it lasts |
|---|---|---|
| A **session** | A browser, after a sign-in | As long as it is used; `24h` without use by default, see [Browser sessions](sessions-and-tokens/sessions.html) |
| An **API token** | A script, a pipeline or an AI agent, as the user who made it | The days chosen when it is made, `90` at most by default, or for ever, see [API tokens](sessions-and-tokens/api-tokens.html) |
| A **token of your identity provider** | An integration that already holds its user's token, from 7.10.0 | What the provider gives it, see [JWT Authentication](authentication/jwt.html) |

AnsibleForms signs the first two with one key, and keeps a list of the ones it ended, shared by every app node. So a session or an API token can always be ended before it expires.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Browser sessions](sessions-and-tokens/sessions.html) | How a session stays alive, how long it lasts, and when a new role reaches it |
| [API tokens](sessions-and-tokens/api-tokens.html) | Who may make one, how long it lives, and whose roles it has |
| [Ending them early](sessions-and-tokens/ending.html) | Sign a user out, revoke a token, or end every session at once |
| [The signing key](sessions-and-tokens/signing-key.html) | The key behind every token, on one node or several |
| [Troubleshooting](sessions-and-tokens/troubleshooting.html) | Users signed out too soon, and scripts answered 401 |
