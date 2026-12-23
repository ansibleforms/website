---
layout: default
title: "Docker e Podman"
parent: "Builder AnsibleForms"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker e Podman
{: .no_toc }

Eseguire il builder con Docker, Docker Compose o Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori che avviano a mano il container del builder.

---

## Docker

Il builder esegue un proprio BuildKit rootless, che richiede due opzioni di sicurezza per creare i suoi user namespace.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Per un builder che chiede di unirsi, dagli come `RTE_TOKEN` un token proprio di almeno 16 caratteri, e `RTE_JOIN_TOKEN` per essere approvato subito. Il [README](https://github.com/ansibleforms/builder#readme) del builder riporta lo stesso comando.

---

## Docker Compose

Lo stesso come servizio, con la sua cartella di lavoro su un volume, così la cache di BuildKit sopravvive a un riavvio.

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

Podman da root esegue il builder con lo stesso comando di Docker, `podman run` al posto di `docker run`. Podman rootless richiede altre due opzioni: `--user 0` e `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un container rootless vive già in uno user namespace, dove rootlesskit non può mappare di nuovo gli id subordinati dell'immagine. Così il builder gira come root del container e avvia direttamente il suo buildkitd. Quel root è l'id non privilegiato dell'utente dell'host, e `--privileged` concede capability solo dentro il namespace di quell'utente: il container non ottiene sull'host più di quanto abbia già l'utente che lo esegue. Il suo buildkitd usa poi lo snapshotter `overlayfs` sul volume di lavoro; `BUILDKIT_SNAPSHOTTER` ne nomina un altro (`native` funziona ovunque ma è lento, `fuse-overlayfs` richiede `--device /dev/fuse`). L'[installer](../../installation/installer.html#a-builder) scrive da solo queste opzioni con Podman rootless.
