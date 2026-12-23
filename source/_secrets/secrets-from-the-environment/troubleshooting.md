---
layout: default
title: Troubleshooting
parent: Secrets from the environment
nav_order: 6
---

# Troubleshooting
{: .no_toc }

A variable that is missing, refused or not what you expect
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: the seed's messages are in the server log, a repository's in its pull output.

---

## The messages

The message names the variable or the field:

| Message | What to do |
|---|---|
| `Seed file references undefined environment variables: LDAP_BIND_PASSWORD` | In the seed: set the variable where the app runs, and start it again. An empty value counts as set |
| `it references undefined environment variables: LDAP_BIND_PASSWORD` | The same, for an entry of a repository: set it, restart, and pull again |
| `password must be an ${ENV} reference: a secret is never written plain in git` | Replace the plain secret by a variable, and change that secret, since git keeps its history |
| `it references DB_PASSWORD, the server's own` | Use a variable of another name: a repository never reads the server's own |

---

## Is the variable there?

These say whether a variable reached the server, without showing its value:

```bash
docker exec <container> sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
kubectl -n ansibleforms exec deployment/<name> -- sh -c 'test -n "$LDAP_BIND_PASSWORD" && echo set || echo missing'
```

---

## The value is set, but the login fails

The value that arrived is probably not the one you typed:

| Where it is set | What to check |
|---|---|
| A Compose `env_file` | A `$` in the value is replaced: put the value between single quotes |
| A file for `docker run --env-file` | Quotes become part of the value: leave them out |
| A Kubernetes `Secret` made from a file or with `base64` | A line break at the end is part of the value: use `--from-literal`, or `printf '%s'` instead of `echo` |
| Anywhere, after a change | The server still has the old value: [restart it](changing-a-secret.html#restarting-the-server) |
