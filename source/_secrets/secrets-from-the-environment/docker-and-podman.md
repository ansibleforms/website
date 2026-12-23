---
layout: default
title: Docker and Podman
parent: Secrets from the environment
nav_order: 3
---

# Docker and Podman
{: .no_toc }

A file, the command line, or a secret of the engine
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: a container gets its variables when it is created, so a new variable takes a new container.

---

## Docker Compose

The project's `.env` file is passed to the app by `env_file`, so a line in it is all it takes. To keep the secrets apart, add a file of their own:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Keep both files out of git and readable by their owner only (`chmod 600`). Compose replaces `$` in their values: put a value that has one between single quotes.

---

## docker run and podman run

Add the variables to the environment file the container starts with, as in the [Docker installation](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Here a value is taken exactly as written, so do not put quotes around it. `-e LDAP_BIND_PASSWORD` without a value passes on the variable of your shell, which keeps the password out of the shell's history.

---

## Podman secrets

Podman keeps a secret itself and can hand it over as a variable:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Docker Swarm secrets

Swarm mounts a secret as a file under `/run/secrets`. AnsibleForms has no `*_FILE` variables, so an entrypoint of your own reads the file into the variable:

```yaml
services:
  app:
    image: ghcr.io/ansibleforms/ansibleforms:7
    secrets:
      - ldap_bind_password
    entrypoint:
      - /bin/sh
      - -c
      - |
        export LDAP_BIND_PASSWORD="$$(cat /run/secrets/ldap_bind_password)"
        exec /usr/bin/tini -- node ./index.js
secrets:
  ldap_bind_password:
    external: true
```

The double `$$` is Compose's way to write one `$`. The last line is the image's own entrypoint, which stops the server cleanly.

---

## From a secret manager, with a script

A script can read the secret and start the container, so nothing is written to the disk:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

The engine keeps the variables of a container: whoever may run `docker inspect` can read them.
