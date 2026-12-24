---
layout: default
title: The encryption secret
parent: Encryption keys
nav_order: 1
---

# The encryption secret
{: .no_toc }

What it encrypts, how to make a good one, and which servers need it
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: [`ENCRYPTION_SECRET`](../../customization/security.html#env_ENCRYPTION_SECRET) is the key of every secret stored in the database.

---

## What it encrypts

Each stored secret is encrypted with AES-256, with a random start value of its own, so two equal passwords do not look alike in the database:

| Stored secret | Where you enter it |
|---|---|
| Passwords, tokens, client keys and key passphrases | [Credentials](../../credentials.html) |
| Slack and Teams webhook addresses | [Notification channels](../../notification-channels.html) |
| The API key of the model, when it was given without a credential | The [chat assistant](../../chat/) in the config seed or a repository; the app asks for a credential |
| The facts and variables of a paused playbook, until its job ends | Nowhere: the [checkpoints](../../jobs/pausing.html) keep them |
| The password fields of a launched job, from 7.13.0 | The form |

The jobs' password fields are not re-encrypted when [the key changes](changing.html). A relaunch of a job made with the old key is then refused, unless [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) still holds that key: launch the form again and enter the password.

These do not depend on it:

- **Local users' passwords** are kept as a one-way hash, so nobody can read them back, with or without the key.
- **Sessions and API tokens** are signed with [`ACCESS_TOKEN_SECRET`](../../sessions-and-tokens/signing-key.html).
- **Secrets in a [secret store](../../secret-stores/)** stay there; only the login of the store itself is in the database.

---

## Making a good one

This makes 32 random characters, which is all the key can hold:

```bash
openssl rand -base64 24
```

| Rule | Why |
|---|---|
| 32 characters | Only the first 32 count. A shorter one is filled up with a text that is public in the source code, so it is weaker than it looks |
| Plain letters, digits and signs, no accents | With an accented letter in it, nothing can be encrypted |
| Not the same as `ACCESS_TOKEN_SECRET` | One that leaks does not give the other away |

---

## Setting it

Set it in the environment of the server, before you store the first credential:

| Where the server runs | Where to set it |
|---|---|
| Kubernetes | The chart's values, a generated `Secret` or one of your own: see [Kubernetes](../../installation/kubernetes.html#3-set-the-credentials) |
| Docker and Podman | The environment file of the app: see [Docker](../../installation/docker.html) |
| Native installation | `app.env`: see [Native](../../installation/native.html) |

The settings pages refuse to edit it, and the API never returns it.

---

## Which servers need it

Every server that reads the database needs the same value:

| Server | Needs it |
|---|---|
| Every controller node and the worker | Yes, the same on all: see [Scaling](../../production/scaling.html) |
| A runner in a socket mode, `outbound` or `inbound` | No |
| A [Node runner](../../rte/run.html) in the deprecated database mode that registers itself | Yes, see [Modes](../../rte/modes.html) |

Give it to nothing else: with the key and a copy of the database, anyone can read every stored secret.
