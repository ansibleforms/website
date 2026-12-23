---
layout: default
title: Changing it
parent: Encryption keys
nav_order: 2
---

# Changing it
{: .no_toc }

Set it for the first time, or replace it, without losing a stored secret
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: from 7.3.0 a new `ENCRYPTION_SECRET` re-encrypts every stored secret at the next start. In older releases, every secret has to be entered again.

---

## How it works

The worker does it at its start, before anything else writes a secret:

1. It finds out which key the stored secrets were encrypted with: the new one, the previous one or the public default.
2. It decrypts each secret with that key, and encrypts it with the new one.
3. It saves them all at once: if anything fails, nothing is changed and the server does not start.

An instance without `AF_ROLE` is its own worker, so its restart is enough.

---

## What to set

It depends on the key in use until now:

| Until now | What to set |
|---|---|
| No `ENCRYPTION_SECRET`, so the public default key | Only `ENCRYPTION_SECRET`, to the new key |
| A key of your own | `ENCRYPTION_SECRET` to the new key, and [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) to the old one, for one start |

---

## Step by step

For one server, with the old key at hand:

1. Make a [backup](../../production/backups.html), and keep the old key in your secret manager: the backup can only be read with that one.
2. Let paused playbooks finish. What they saved is not re-encrypted, so they cannot go on after a restart with the new key.
3. Set the variables as above, for example:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Restart the server, and look for this line in its log:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Remove `ENCRYPTION_SECRET_PREVIOUS`, and restart once more.
6. Keep the new key in your secret manager.

---

## With several nodes

A controller node with the old key cannot read a secret encrypted with the new one, and one that saves a credential would write it with the old key. So change them all together:

1. Stop the controller nodes and the worker.
2. Set the new `ENCRYPTION_SECRET` on all of them, and `ENCRYPTION_SECRET_PREVIOUS` on the worker.
3. Start the worker, and wait for the line in its log.
4. Start the controller nodes.
5. Give the new key to every [Node runner](../../rte/run.html) in database mode that registers itself. A runner in a socket mode needs nothing.

---

## If the key leaked

A new key protects what is stored from now on, not what was already copied. When someone may have had both the old key and the database or a backup, change the passwords and tokens themselves too, in the systems they belong to.
