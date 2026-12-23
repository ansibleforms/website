---
layout: default
title: "Docker y Podman"
parent: "Secretos desde el entorno"
nav_order: 3
translated_from: b8132f664bd1df8290cc6d254e9612501c20feff
---

# Docker y Podman
{: .no_toc }

Un archivo, la línea de comandos o un secreto del motor
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores: un contenedor recibe sus variables cuando se crea, así que una variable nueva requiere un contenedor nuevo.

---

## Docker Compose

El archivo `.env` del proyecto se pasa a la aplicación con `env_file`, así que basta con una línea en él. Para mantener los secretos aparte, añade un archivo propio para ellos:

```yaml
services:
  app:
    env_file:
      - ./.env
      - ./secrets.env      # LDAP_BIND_PASSWORD=...
```

Mantén ambos archivos fuera de git y legibles solo por su propietario (`chmod 600`). Compose sustituye `$` en sus valores: pon entre comillas simples un valor que lo contenga.

---

## docker run y podman run

Añade las variables al archivo de entorno con el que arranca el contenedor, como en la [instalación con Docker](../installation/docker.html):

```bash
docker run --env-file /srv/apps/ansibleforms/ansibleforms.env ...
```

Aquí un valor se toma exactamente como está escrito, así que no lo pongas entre comillas. `-e LDAP_BIND_PASSWORD` sin valor pasa la variable de tu shell, lo que mantiene la contraseña fuera del historial del shell.

---

## Secretos de Podman

Podman guarda él mismo un secreto y puede entregarlo como variable:

```bash
printf '%s' "$LDAP_BIND_PASSWORD" | podman secret create ldap_bind_password -
podman run --secret ldap_bind_password,type=env,target=LDAP_BIND_PASSWORD ...
```

---

## Secretos de Docker Swarm

Swarm monta un secreto como archivo en `/run/secrets`. AnsibleForms no tiene variables `*_FILE`, así que un entrypoint propio lee el archivo y lo pone en la variable:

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

El doble `$$` es la forma de Compose de escribir un solo `$`. La última línea es el entrypoint de la propia imagen, que detiene el servidor de forma limpia.

---

## Desde un gestor de secretos, con un script

Un script puede leer el secreto y arrancar el contenedor, así que no se escribe nada en el disco:

```bash
export LDAP_BIND_PASSWORD="$(vault kv get -field=password secret/ansibleforms/ldap)"
docker run -e LDAP_BIND_PASSWORD ...
```

El motor conserva las variables de un contenedor: quien pueda ejecutar `docker inspect` puede leerlas.
