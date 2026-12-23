---
layout: default
title: "Docker y Podman"
parent: "Builder de AnsibleForms"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker y Podman
{: .no_toc }

Ejecutar el builder con Docker, Docker Compose o Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores que arrancan a mano el contenedor del builder.

---

## Docker

El builder ejecuta su propio BuildKit rootless, que necesita dos opciones de seguridad para crear sus namespaces de usuario.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Para un builder que pide unirse, dale como `RTE_TOKEN` un token propio de al menos 16 caracteres, y `RTE_JOIN_TOKEN` para que se apruebe enseguida. El [README](https://github.com/ansibleforms/builder#readme) del builder contiene el mismo comando.

---

## Docker Compose

Lo mismo como servicio, con su carpeta de trabajo en un volumen para que la caché de BuildKit sobreviva a un reinicio.

```yaml
services:
  builder:
    image: ghcr.io/ansibleforms/ansibleforms-rte-builder:7
    restart: unless-stopped
    security_opt: [seccomp=unconfined, apparmor=unconfined]
    environment:
      CONTROLLER_URL: https://forms.example.com
      RTE_NAME: builder-1
      RTE_TOKEN: ${RTE_TOKEN}
    volumes:
      - builder:/home/node/work
volumes:
  builder:
```

---

## Podman

Podman como root ejecuta el builder con el mismo comando que Docker, `podman run` en lugar de `docker run`. Podman rootless necesita dos opciones más: `--user 0` y `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un contenedor rootless ya vive en un namespace de usuario, donde rootlesskit no puede volver a mapear los ids subordinados de la imagen. Por eso el builder se ejecuta como el root del contenedor y arranca su buildkitd directamente. Ese root es el id sin privilegios del propio usuario del host, y `--privileged` concede capacidades solo dentro del namespace de ese usuario: el contenedor no obtiene en el host más de lo que ya tiene el usuario que lo ejecuta. Su buildkitd usa entonces el snapshotter `overlayfs` en el volumen de trabajo; `BUILDKIT_SNAPSHOTTER` nombra otro (`native` funciona en cualquier sitio pero es lento, `fuse-overlayfs` necesita `--device /dev/fuse`). El [instalador](../../installation/installer.html#a-builder) escribe estas opciones él mismo con Podman rootless.
