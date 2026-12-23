---
layout: default
title: Secrets from the environment
nav_order: 3
has_children: true
has_toc: false
---

# Secrets from the environment
{: .no_toc }

Get a password or a token to the config seed or a git repository without writing it there
{: .fs-6 .fw-300 }

---

For administrators who keep the configuration of AnsibleForms in a file: how a `${VARIABLE}` in it gets its value, on each platform.

---

## How it works

The [config seed](seed/) and the files of a [git repository](repositories/config-as-code.html) name a secret instead of holding it. The value comes from an environment variable of the server:

```yaml
controller_credentials:
  - name: ldap-bind
    credential_type: ldap
    user: cn=ansibleforms,ou=services,dc=example,dc=com
    password: ${LDAP_BIND_PASSWORD}
```

This is how a repository's file starts; in the config seed the same entries go under `credentials:` and its `items:`, see [Example](seed/example.html).

So a secret takes two steps:

1. Write `${LDAP_BIND_PASSWORD}` in the file, in place of the password.
2. Set `LDAP_BIND_PASSWORD` in the environment of the server, as the pages below show.

The variables are set where the **app** runs, on every app node when there are several. A runner does not need them.

---

## In this section

Start with the page of your platform:

| Page | What it covers |
|---|---|
| [Variables in a file](secrets-from-the-environment/variables-in-files.html) | How to write one, and how the seed and a repository differ |
| [Kubernetes](secrets-from-the-environment/kubernetes.html) | A `Secret`, External Secrets, Sealed Secrets, SOPS and the Vault injector |
| [Docker and Podman](secrets-from-the-environment/docker-and-podman.html) | Compose, `docker run`, Podman and Swarm secrets, or a script |
| [Without a container](secrets-from-the-environment/without-a-container.html) | The native installation, a service of your own, or a shell |
| [Changing a secret](secrets-from-the-environment/changing-a-secret.html) | A new value, on each platform |
| [Troubleshooting](secrets-from-the-environment/troubleshooting.html) | The messages, and checking that a variable arrived |

---

## Without environment variables

A [secret store](secret-stores/) avoids the variables: AnsibleForms reads the secret from HashiCorp Vault or CyberArk when it needs it.

```yaml
controller_credentials:
  - name: production-db
    credential_type: database
    db_type: mysql
    host: db.example.com
    port: 3306
    secret_store: vault
    secret_ref: secret/forms/production-db
```

The file then names where the secret is, and not a variable. A changed secret is used without a restart, once the store's cache time has passed (60 seconds unless changed). Only the login of the store itself still needs a variable, or is typed in the app.
