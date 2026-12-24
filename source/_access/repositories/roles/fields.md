---
layout: default
title: Role fields
parent: Roles
nav_order: 3
---

# Role fields
{: .no_toc }

Everything a role can hold
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins who write roles by hand, or want to know what a role can limit.

---

## The fields

Each entry of `controller_roles:` has these fields; a role names at least one group or one user, the `default` role aside.

| Field | What it holds |
|---|---|
| `name` | The role's name, unique among the roles; a form lists it in its `roles` |
| `description` | What the role is for, shown in the roles list |
| `groups` | The groups whose members get the role, each with its prefix: `local/operators`, `ldap/Domain Admins` |
| `users` | The users who get the role, each with its prefix: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | What the role's users may do, see [Role options](../role-options.html) |
| `credentials` | The credentials the role's users may use, as regular expressions matching the whole name (from 7.0.0) |
| `secretStores` | The secret stores the role's users may read inline, by name (from 7.0.0) |
| `runners` | The runners the role's jobs may run on, by name (from 7.0.0) |

The `default` role takes only `name`, `description` and `options`, without the `admin` option: a group, a user or a limit in it is refused.

---

## Limits on credentials, secret stores and runners

A user none of whose roles lists `credentials` may use every credential. Once one of their roles lists them, they may use what any of the roles that list them allows, and the `admin` role is never limited; `__self__` is AnsibleForms' own database. A launch that needs a credential the roles do not allow is refused before the job is created. When the roles list `credentials` but no `secretStores`, a secret read inline has to match `credentials` too, with its whole reference, such as `vault:secret/myapp/.*`. `secretStores` and `runners` combine across roles the same way: `runners` limits the form's `runner`, or the default runner when it names none.
