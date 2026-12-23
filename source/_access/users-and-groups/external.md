---
layout: default
title: External users and groups
parent: Users and groups
nav_order: 3
redirect_from:
  - /users-and-groups/directory.html
---

# External users and groups
{: .no_toc }

The users and groups of LDAP, Entra ID and OIDC
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: external users and groups come from LDAP, Entra ID or OIDC. This page says what the app keeps of them.

---

## An external user's page

An LDAP, Entra ID or OIDC user has its page at `/settings/users/<source>/<name>`, with `ldap`, `azuread` or `oidc` as source, such as `/settings/users/ldap/jdoe`. It shows what was recorded at the user's last sign-in, read only, since the directory or the identity provider owns who the user is and their groups. Only the **Allow sign-in** switch and the roles can be changed here.

Its tabs are those of a local user. **Details** has the **Allow sign-in** switch, the username, the source, the name, the email, when the user was first seen and their last sign-in. The switch is written by **Save**. **Groups** lists the groups of the last sign-in. **Roles** lists the user's roles, with **Add role** and **Remove from role** for those that name the user itself. **API tokens** lists the user's API tokens, and **Revoke** ends one at once.

---

## Ending sessions and forgetting a user

At the top right, **End sessions** signs the user out everywhere now. **Forget** removes the record, which comes back at their next sign-in; their jobs, stored jobs and schedules stay. A blocked user cannot be forgotten, since that would let them in again: the server answers `409`, so allow their sign-in first. A user listed only because a role names them has no record yet, so there is nothing to forget.

The groups of this record are also the groups the user's session works with, read live. Forgetting a user who is signed in leaves them without groups, and without the roles those groups give, until they sign in again.

---

## An external group's page

An external group has its page at `/settings/groups/<source>/<name>`, with the tabs **Details**, **Users** (the users seen in it at their last sign-in), **Roles** and **Forms**. It is read only but for its roles: **Add role** and **Remove from role** on the **Roles** tab change which roles name the group.
