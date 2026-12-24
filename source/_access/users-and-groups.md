---
layout: default
title: Users and groups
nav_order: 3
has_children: true
has_toc: false
permalink: /users-and-groups.html
---

# Users and groups
{: .no_toc }

The local users and groups, the LDAP and single sign-on ones beside them, and blocking a sign-in
{: .fs-6 .fw-300 }

---

For administrators: manage who may sign in under **Settings > Access > Users** and **Groups**, with the `showSettings` role option. From 7.13.0 the `showAccessSettings` [option](repositories/role-options.html) alone is enough, for the accounts and groups with no more rights than your own.

The built-in admin, the login order and the role mapping of local accounts are on [Local accounts](authentication/local.html).

---

## The lists

The **Users** and **Groups** lists show the local users and groups and, beside them, the LDAP and single sign-on ones. A user or group of LDAP, Entra ID or OIDC is listed once it has signed in (or has been seen in a sign-in), or once a role names it. The **Source** column says where each comes from: Local, LDAP, Microsoft Entra ID or OIDC. From 7.3.0 the **Users** list also has a **Last sign-in** column, which says when each user last signed in.

A row opens the page of its user or group. **Add user** and **Add group** create a local one. From 7.8.0 the local users and groups can also be kept in a git repository, see [Config as code](repositories/config-types.html#users-and-groups).

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Local users](users-and-groups/local-user.html) | Add a user, its page, and its groups |
| [Local groups](users-and-groups/local-group.html) | Add a group, its users and its roles |
| [External users and groups](users-and-groups/external.html) | The users and groups of LDAP, Entra ID and OIDC |
| [Blocking a sign-in](users-and-groups/blocking-a-sign-in.html) | Keep a user out without deleting anything |
| [Accounts that grant admin](users-and-groups/admin-accounts.html) | The users and groups only an admin may change |
