---
layout: default
title: What users see
parent: Disclaimer
nav_order: 1
---

# What users see
{: .no_toc }

The dialog, when it comes back, and what the API answers until then
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: what an enabled disclaimer changes for users and for scripts.

---

## The dialog

With a version enabled, every user who signs in gets it in a dialog before anything else, admins included:

1. They read its title and its text.
2. They tick the checkbox, then click **Accept**. **Decline**, in red, signs them out instead.

From 7.3.0 the page behind the dialog is blurred until they answer.

---

## When users are asked again

A user accepts each version once, so the next sign-in does not ask again. These do:

| What an admin does | Who is asked again |
|---|---|
| Enables [another version](versions.html#enabling-a-version) | Every user who has not accepted that one |
| Saves a [changed text](versions.html#changing-the-text) with **Ask everyone again** | Every user |
| Uses [**Ask again**](acceptances.html#asking-users-again) on acceptances | Those users |

They get the dialog at their next page or action, without signing in again.

---

## What the API answers

Until the user accepts, the API answers the calls of their session with status `403` and the code `disclaimer_required`. Three things keep working:

- `/api/v2/disclaimer`, to read, accept or decline it.
- `/api/v2/profile`, the user's own profile.
- The live events the browser follows.

An [API token](../profile/api-token.html) is never asked, since a script has no one to click.
