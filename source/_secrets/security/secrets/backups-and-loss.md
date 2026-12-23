---
layout: default
title: Backups and a lost key
parent: Encryption keys
nav_order: 3
---

# Backups and a lost key
{: .no_toc }

Restore on another host, or start again without the old key
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: a backup holds the stored secrets encrypted, and never the key they need.

---

## What a backup needs

A backup leaves out `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` and `ACCESS_TOKEN_SECRET` on purpose: who finds the backup cannot read the secrets in it. Keep with each backup, in another place, the key that was in use when it was made. See [Backups](../../production/backups.html).

---

## Restoring it

What to set depends on the key of the server you restore on:

| The server has | What to do |
|---|---|
| The key the backup was made with | Nothing more: restore it |
| Another key, such as a new host or a key changed since | Restore it, set `ENCRYPTION_SECRET_PREVIOUS` to the backup's key and restart: the restored secrets are [re-encrypted](changing.html) with the server's key |

Until that restart, whatever uses a stored secret fails to sign in.

---

## When the key is lost

Nothing can bring the stored secrets back: not AnsibleForms, not a backup. Look first in the places a copy may be:

- The `Secret` in the cluster. The one the Helm chart generated survives `helm uninstall`.
- The environment file of the app, and the backups of that host.
- A container that still runs, or a stopped one: `docker inspect <container>` shows its variables.

Without the key, the server refuses to start, since it cannot read what is stored. To go on without the old secrets:

1. Stop the server, and make a copy of the database.
2. Set a new `ENCRYPTION_SECRET`, and keep a copy of it this time.
3. Remove the mark of the old key from the database:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Start the server. The stored secrets are still there, but unreadable.
5. Enter each secret again: the credentials, the webhook addresses, and the chat assistant's API key when it is not a credential.

{: .warning }
> Do this only when the key is really gone. If you find it later, only the copy of the database from step 1 can still be read with it.

Local users sign in as before. Secrets kept in the [config seed](../../seed/) come back at the start, and those of a [repository](../../repositories/config-as-code.html) with its next pull.
