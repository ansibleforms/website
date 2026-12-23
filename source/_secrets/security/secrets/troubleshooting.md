---
layout: default
title: Troubleshooting
parent: Encryption keys
nav_order: 4
---

# Troubleshooting
{: .no_toc }

The messages at the start, and what to do
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: the messages about the key are in the server log, those of the worker when `AF_ROLE` splits the server. Most start with `[SECURITY]`.

---

## The messages

Each one says whether anything was changed:

| Message | What to do |
|---|---|
| `ENCRYPTION_SECRET is not set. Stored passwords are encrypted with the default key` | Only a warning. [Set a key](encryption-secret.html#setting-it): the stored secrets are re-encrypted with it |
| `The stored secrets were encrypted with a key that is not ENCRYPTION_SECRET` | The server does not start, and nothing was changed. Set `ENCRYPTION_SECRET_PREVIOUS` to the old key, or put the old key back |
| `Could not re-encrypt the stored secrets with ENCRYPTION_SECRET, nothing was changed` | The rest of the message says why. The secrets still have the old key |
| `Re-encrypted 14 stored secrets from the default key with ENCRYPTION_SECRET` | Nothing: it worked |

---

## The key was not changed, but the server refuses to start

The value that reaches the server is then not the one you think:

| What to check | Why |
|---|---|
| Quotes around the value | `docker run --env-file` makes them part of the key |
| A `$` in the value | Docker Compose replaces it: put the value between single quotes |
| A line break at the end | A `Secret` made with `echo` holds one: use `printf '%s'` |
| Another file or `Secret` | The new container reads another one than before |

More on this is on [Secrets from the environment](../../secrets-from-the-environment/troubleshooting.html).

---

## Every sign-in to another system fails

LDAP, the runners and the repositories all refuse their password at once when a node reads the secrets with another key:

- **On one node only**: it does not have the same `ENCRYPTION_SECRET` as the others.
- **After a restore**: the backup was made with another key, see [Restoring it](backups-and-loss.html#restoring-it).
- **`Invalid key length` in the log**: the key has an accented letter in it, see [Making a good one](encryption-secret.html#making-a-good-one).
