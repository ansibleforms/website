---
layout: default
title: Accounts that grant admin
parent: Users and groups
nav_order: 5
---

# Accounts that grant admin
{: .no_toc }

The users and groups only an admin may change
{: .fs-6 .fw-300 }

---

For administrators who give `showSettings` or, from 7.13.0, `showAccessSettings` to users without the admin role.

The [admin role](../repositories/roles/admin-and-default.html#the-admin-role) names local groups and users, so only an admin may change the accounts and groups it names. From 7.6.0 the same goes for every other role with the [`admin` option](../repositories/role-options.html): below, the admin role stands for all of them. A user with `showSettings` but without the admin role cannot change, block, re-group, set the password of, revoke the API tokens of or delete a local account the admin role names (by itself or through one of its groups). Nor can they create, rename or delete a group the admin role names, or put a user into one. The same holds for an LDAP or SSO user who maps to the admin role: blocking it, ending its sessions, forgetting it and revoking its API tokens are an admin's. The server answers such a request `403`.

A user with `showAccessSettings` but not `showSettings` is limited further: they can only change the accounts and groups with no more rights than their own, whether or not those are an admin's.
