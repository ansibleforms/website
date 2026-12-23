---
layout: default
title: Your profile
nav_order: 7
has_children: true
has_toc: false
description: Your account, preferences, notifications, password, permissions, approvals and API tokens
permalink: /profile/
---

# Your profile
{: .no_toc }

Your account, preferences, notifications, password, permissions, approvals and API tokens
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For every user: your own account, preferences, notifications, password, permissions, approvals and API tokens.

Open your profile from the avatar at the top right: **Profile**.

---

## Opening a view

The left menu lists the profile's views in alphabetical order. Each view has its own address, so you can link to it directly:

| View | Address |
|---|---|
| Account | `/profile/account` |
| API tokens | `/profile/token` |
| Approvals | `/profile/approvals` |
| Notifications | `/profile/notifications` |
| Password | `/profile/password` |
| Permissions | `/profile/permissions` |
| Preferences | `/profile/preferences` |

`/profile` alone opens the first view of the menu. Views your roles do not allow are hidden; their address opens the first view instead. **API tokens** is shown only when one of your roles has the `allowApiTokens` role option, and **Notifications** only when one has `showJobs`.

**Approvals** and **Notifications** are new in 7.12.0. **Approvals** hands your approvals to someone else while you are away: see [Delegating your approvals](approvals/delegating.html).

---

## In this section

Each topic is described on its own page:

| Page | What it covers |
|---|---|
| [Account and password](account.html) | Who you are signed in as, and changing the password of a local account |
| [Preferences](preferences.html) | Language, theme, dates and menu width |
| [Notifications](notifications.html) | Desktop notifications about your jobs, and which jobs raise one |
| [Permissions](permissions.html) | What your roles allow you to do |
| [Approvals](approvals.html) | Approve jobs, and hand your approvals on while you are away |
| [API token](api-token.html) | Create a token for scripts and AI agents |
