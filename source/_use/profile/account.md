---
layout: default
title: Account
parent: Your profile
nav_order: 1
---

# Account
{: .no_toc }

Who you are signed in as
{: .fs-6 .fw-300 }

---

The Account view shows who you are signed in as and what determines your access. From 7.12.0 it has three tabs, each a read-only table like its list under **Settings > Access**, showing only you:

- **User**: your row of the users list, with your username, its source (a local account, LDAP, Microsoft Entra ID or OpenID Connect), email and last sign-in.
- **Groups**: the groups that come with your login, such as `local/admins` or `ldap/Domain Admins`.
- **Roles**: the [roles](../repositories/roles.html) that match those groups and your user. They determine which forms you see and which options you have.

Each tab has its own address (`/profile/account/groups`, `/profile/account/roles`) and its own search, columns and export, as on any list. Before 7.12.0 the view was one card of rows.
