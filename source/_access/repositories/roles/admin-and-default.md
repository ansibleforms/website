---
layout: default
title: The admin and default roles
parent: Roles
nav_order: 2
---

# The admin and default roles
{: .no_toc }

The two roles that are always there
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins: who has everything, and what everyone gets.

Every set of roles has an `admin` and a `default` role, and the roles page shows both as **Required**: a save without either is refused.

---

## The admin role

The members of `admin` are admins: every form, the designer, the settings and the users. A role of another name makes its members admins too with the [`admin` option](../role-options.html), so a team keeps its own naming (`platformAdmins`, `infra_admins`). When the roles cannot be read at all, the members of `local/admins` still get the `admin` role, so they can sign in and fix them.

---

## The default role

Every signed-in user has the `default` role, so a form with `roles: [default]` is open to everyone who can sign in. There is no anonymous access: nobody gets this role without signing in. It names no groups and no users, since it already applies to everyone, nor can it set the `admin` option or limit the credentials, secret stores or runners. Its `options` are everyone's defaults, as described under [Role options](../role-options.html).

---

## Its old name, public

`default` was called `public` before 7.0.0, and the old name keeps working:

- **In a form**, `roles: [public]` still matches every user, so forms in your repositories need no change.
- **In the base configuration**, a role called `public` is renamed `default` when it loads, a backup taken first.
- **In a roles file**, one in the local folder is renamed in the file. One in a repository is served as `default`, with a warning in the log, until you rename it in git.
- **In a ytt template**, the role is renamed in what it produces only, with a warning; 8.0 refuses `public` there.

A set of roles with both a `default` and a `public` role is refused, because they are the same role.
