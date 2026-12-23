---
layout: default
title: Variables in a file
parent: Secrets from the environment
nav_order: 1
---

# Variables in a file
{: .no_toc }

Write a variable in place of a secret, in the config seed or in git
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: what `${VARIABLE}` does in a file, and where the rules of the seed and of a repository differ.

---

## Writing a variable

A variable is written as `${NAME}`, with letters, digits and `_` in its name:

| You write | What happens |
|---|---|
| `password: ${LDAP_BIND_PASSWORD}` | The value of the variable is the password |
| `password: ${LDAP_BIND_PASSWORD:-changeme}` | Not a variable: there are no default values |
| `password: $LDAP_BIND_PASSWORD` | Not a variable: the braces are needed |

Choose names that say what the secret is for, and that are not a [setting of the server](../customization/).

---

## The seed and a repository

The [config seed](../seed/) and the files of a [git repository](../repositories/config-as-code.html) read the variables with slightly different rules:

| | Config seed | Git repository |
|---|---|---|
| Where `${VARIABLE}` is replaced | In every text value | In the secret fields only, such as `password`, `client_key` or `api_key`; elsewhere it stays as written |
| A secret written plain | Accepted, so take care to use a variable | Refused, and named in the pull output |
| A variable that is not set | The server refuses to start, and names it | The entry is refused, and named in the pull output |
| The server's own variables (`DB_*`, `ACCESS_TOKEN_*`, `ENCRYPTION_*`, `ADMIN_*`, `METRICS_TOKEN`, `RTE_JOIN_TOKEN` …) | Can be read | Refused, so a file in git can never read them |

A repository is stricter because more people may push to it than may change the server.

---

## Changing the secret in the app

When an entry in git gives a secret as a variable, the app refuses a new value typed on that object's page, since the next pull would undo it. [Change the variable](changing-a-secret.html), or the entry in git.

A secret left out of an entry in git keeps the value typed in the app.
