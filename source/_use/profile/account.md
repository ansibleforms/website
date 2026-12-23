---
layout: default
title: Account and password
parent: Your profile
nav_order: 1
redirect_from:
  - /profile/password.html
---

# Account and password
{: .no_toc }

Who you are signed in as, and changing the password of a local account
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For every user: the **Account** and **Password** views of your [profile](./).

---

## Account

The Account view shows who you are signed in as and what determines your access. From 7.12.0 it has three tabs, each a table like its list under **Settings > Access**, showing only you:

- **User**: your row of the users list, with your username, its source (a local account, LDAP, Microsoft Entra ID or OpenID Connect), email and last sign-in. A click on it opens your own page, where you change your description and, for a local account, the email AnsibleForms sends your mails to. The email of an LDAP, Entra ID or OpenID Connect account comes from its directory at each sign-in.
- **Groups**: the groups that come with your login, such as `local/admins` or `ldap/Domain Admins`.
- **Roles**: the [roles](../repositories/roles.html) that match those groups and your user. They determine which forms you see and which options you have.

Each tab has its own address (`/profile/account/groups`, `/profile/account/roles`) and its own search, columns and export, as on any list. Before 7.12.0 the view was one card of rows.

---

## Password

Enter your current password and the new one twice, then click **Change password**. This ends all your sessions, so you sign in again with the new password.

LDAP, Entra ID and OpenID Connect accounts change their password with that provider instead.
