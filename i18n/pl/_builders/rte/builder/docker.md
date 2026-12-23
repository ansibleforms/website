---
layout: default
title: "Docker i Podman"
parent: "Builder AnsibleForms"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker i Podman
{: .no_toc }

Uruchamianie buildera przez Docker, Docker Compose lub Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dla administratorów, którzy uruchamiają kontener buildera ręcznie.

---

## Docker

Builder uruchamia własny BuildKit bez roota, który potrzebuje dwóch opcji bezpieczeństwa, aby tworzyć przestrzenie nazw użytkownika.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Builderowi, który prosi o dołączenie, daj własny token o co najmniej 16 znakach jako `RTE_TOKEN`, a `RTE_JOIN_TOKEN`, aby został zatwierdzony od razu. [README](https://github.com/ansibleforms/builder#readme) buildera zawiera to samo polecenie.

---

## Docker Compose

To samo jako usługa, z folderem roboczym na wolumenie, aby pamięć podręczna BuildKit przetrwała restart.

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

Podman jako root uruchamia builder tym samym poleceniem co Docker, z `podman run` zamiast `docker run`. Podman bez roota potrzebuje jeszcze dwóch opcji: `--user 0` i `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Kontener bez roota działa już w przestrzeni nazw użytkownika, w której rootlesskit nie może ponownie zmapować podrzędnych id obrazu. Dlatego builder działa jako root kontenera i uruchamia swój buildkitd bezpośrednio. Ten root to własne nieuprzywilejowane id użytkownika hosta, a `--privileged` daje uprawnienia tylko w przestrzeni nazw tego użytkownika: kontener nie dostaje na hoście więcej, niż ma już użytkownik, który go uruchamia. Jego buildkitd używa wtedy snapshottera `overlayfs` na wolumenie roboczym; `BUILDKIT_SNAPSHOTTER` wskazuje inny (`native` działa wszędzie, ale wolno, `fuse-overlayfs` wymaga `--device /dev/fuse`). [Instalator](../../installation/installer.html#a-builder) sam zapisuje te opcje pod Podmanem bez roota.
