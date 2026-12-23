---
layout: default
title: The signing key
parent: Sessions and tokens
nav_order: 4
---

# The signing key
{: .no_toc }

The key behind every token, on one node or several
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: `ACCESS_TOKEN_SECRET` signs every session and API token, so whoever has it can make their own.

---

## Setting it

Set [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) to a long random text before the instance is used:

```bash
openssl rand -hex 32
```

It is set in the environment only: the settings pages never show nor change it, and backups leave it out. Keep a copy in your secret manager, next to the [encryption secret](../security/secrets.html).

---

## When it is not set

AnsibleForms then makes a random key at each start, and logs a `[SECURITY]` warning:

- Every restart signs everyone out.
- Every API token stops working at the restart, those that never expire included.
- A node with `AF_ROLE=controller` refuses to start.

---

## Several nodes

Every controller node needs the same `ACCESS_TOKEN_SECRET`, so that a token given by one is accepted by the others. The list of ended tokens is in the database: a sign-out or a revoke on one node counts on all of them. See [Scaling](../production/scaling.html).

---

## Changing it

1. Set the new value on every app node.
2. Restart them.
3. Users sign in again, and the owners of API tokens make new ones.

It does not touch the passwords and credentials stored in the database: `ENCRYPTION_SECRET` protects those.
