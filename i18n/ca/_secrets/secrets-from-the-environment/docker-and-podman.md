---
layout: default
title: "Docker i Podman"
parent: "Secrets des de l'entorn"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker i Podman
{: .no_toc }

Un fitxer, la línia d'ordres, o un secret del motor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: un contenidor rep les seves variables quan es crea, així que una variable nova necessita un contenidor nou.

---

## Docker Compose

El fitxer `.env` del projecte es passa a l'aplicació amb `env_file`, així que n'hi ha prou amb una línia allà. Per separar els secrets, afegeix un fitxer propi per a ells:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Mantén tots dos fitxers fora de git i llegibles només pel seu propietari (`chmod 600`). Compose substitueix `$` als seus valors: posa entre cometes simples un valor que en tingui un.

---

## docker run i podman run

Afegeix les variables al fitxer d'entorn amb què s'inicia el contenidor, com a la [instal·lació amb Docker](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Aquí un valor es pren exactament com està escrit, així que no el posis entre cometes. `-e LDAP_BIND_PASSWORD` sense valor passa la variable del teu shell, cosa que manté la contrasenya fora de l'historial del shell.

---

## Secrets de Podman

Podman guarda ell mateix un secret i el pot lliurar com a variable:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Secrets de Docker Swarm

Swarm munta un secret com a fitxer a `/run/secrets`. AnsibleForms no té variables `*_FILE`, així que un entrypoint propi llegeix el fitxer i el posa a la variable:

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

El doble `$$` és la manera de Compose d'escriure un sol `$`. L'última línia és l'entrypoint de la imatge mateixa, que atura el servidor netament.

---

## Des d'un gestor de secrets, amb un script

Un script pot llegir el secret i iniciar el contenidor, de manera que no s'escriu res al disc:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

El motor conserva les variables d'un contenidor: qui pugui executar `docker inspect` les pot llegir.
