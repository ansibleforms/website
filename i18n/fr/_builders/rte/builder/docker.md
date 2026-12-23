---
layout: default
title: "Docker et Podman"
parent: "Builder AnsibleForms"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker et Podman
{: .no_toc }

Exécuter le builder avec Docker, Docker Compose ou Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs qui démarrent le conteneur du builder à la main.

---

## Docker

Le builder exécute son propre BuildKit rootless, qui a besoin de deux options de sécurité pour créer ses espaces de noms utilisateur.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Pour un builder qui demande à rejoindre l'instance, donnez-lui comme `RTE_TOKEN` un jeton à lui d'au moins 16 caractères, et `RTE_JOIN_TOKEN` pour être approuvé aussitôt. Le [README](https://github.com/ansibleforms/builder#readme) du builder contient la même commande.

---

## Docker Compose

La même chose sous forme de service, son dossier de travail sur un volume pour que le cache de BuildKit survive à un redémarrage.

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

Podman en root exécute le builder avec la même commande que Docker, `podman run` à la place de `docker run`. Podman rootless demande deux options de plus : `--user 0` et `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un conteneur rootless vit déjà dans un espace de noms utilisateur, où rootlesskit ne peut pas mapper une seconde fois les ids subordonnés de l'image. Le builder s'exécute donc en tant que root du conteneur et démarre directement son buildkitd. Ce root est l'id non privilégié de l'utilisateur de l'hôte, et `--privileged` n'accorde des capacités que dans l'espace de noms de cet utilisateur : le conteneur n'obtient rien de plus sur l'hôte que ce dont dispose déjà l'utilisateur qui l'exécute. Son buildkitd utilise alors le snapshotter `overlayfs` sur le volume de travail ; `BUILDKIT_SNAPSHOTTER` en nomme un autre (`native` fonctionne partout mais est lent, `fuse-overlayfs` demande `--device /dev/fuse`). L'[installateur](../../installation/installer.html#a-builder) écrit lui-même ces options sous Podman rootless.
