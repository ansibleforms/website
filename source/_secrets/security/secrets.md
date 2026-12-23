---
layout: default
title: Encryption keys
nav_order: 4
has_children: true
has_toc: false
---

# Encryption keys
{: .no_toc }

The two master secrets, what they protect, and how to change them
{: .fs-6 .fw-300 }

---

For administrators: the keys AnsibleForms itself needs. The secrets it signs in to other systems with are [credentials](../credentials.html), and how a secret reaches them is on [Secrets from the environment](../secrets-from-the-environment.html).

---

## The two master secrets

Two secrets protect everything else, and each does a job of its own:

| Secret | What it protects | If it is not set | If it changes |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | The passwords and tokens stored in the database | A default key is used, which is public in the source code | The stored secrets are [re-encrypted](secrets/changing.html), when you give the old key too |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | The sessions and the API tokens | A random key is made at each start, so every restart signs everyone out | Every session and API token ends |

Set both before the instance holds real data:

1. Make two different random values, one for each.
2. Put them in the environment of the server, never in a file you commit.
3. Keep a copy of both in your secret manager: AnsibleForms never shows them, and leaves them out of its backups.

While one is missing, each start logs a `[SECURITY]` warning, and the **Secrets** check of [Monitoring](../production/monitoring.html) is amber.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [The encryption secret](secrets/encryption-secret.html) | What it encrypts, how to make a good one, and which servers need it |
| [Changing it](secrets/changing.html) | Set it for the first time, or replace it, without losing a stored secret |
| [Backups and a lost key](secrets/backups-and-loss.html) | Restore on another host, or start again without the old key |
| [Troubleshooting](secrets/troubleshooting.html) | The messages at the start, and what to do |
| [The signing key](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, in the Sessions and tokens section |
