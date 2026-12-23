---
layout: default
title: "Docker i Podman"
parent: "Builder d'AnsibleForms"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker i Podman
{: .no_toc }

Executar el builder amb Docker, Docker Compose o Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors que inicien a mà el contenidor del builder.

---

## Docker

El builder executa el seu propi BuildKit sense root, que necessita dues opcions de seguretat per crear els seus espais de noms d'usuari.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Per a un builder que demana unir-se, dona-li un token propi d'almenys 16 caràcters com a `RTE_TOKEN`, i `RTE_JOIN_TOKEN` perquè s'aprovi a l'instant. El [README](https://github.com/ansibleforms/builder#readme) del builder conté la mateixa ordre.

---

## Docker Compose

El mateix com a servei, amb la seva carpeta de treball en un volum perquè la memòria cau de BuildKit sobrevisqui a un reinici.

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

Podman com a root executa el builder amb la mateixa ordre que Docker, `podman run` en lloc de `docker run`. Podman sense root necessita dues opcions més: `--user 0` i `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Un contenidor sense root ja viu en un espai de noms d'usuari, on rootlesskit no pot tornar a assignar els ids subordinats de la imatge. Així, el builder s'executa com a root del contenidor i inicia el seu buildkitd directament. Aquest root és l'id sense privilegis de l'usuari de l'amfitrió, i `--privileged` només concedeix capacitats dins de l'espai de noms d'aquest usuari: el contenidor no obté a l'amfitrió res més del que ja té l'usuari que l'executa. El seu buildkitd fa servir llavors el snapshotter `overlayfs` al volum de treball; `BUILDKIT_SNAPSHOTTER` n'indica un altre (`native` funciona a tot arreu però és lent, `fuse-overlayfs` necessita `--device /dev/fuse`). L'[instal·lador](../../installation/installer.html#a-builder) escriu ell mateix aquestes opcions amb Podman sense root.
