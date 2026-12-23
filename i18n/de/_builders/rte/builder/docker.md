---
layout: default
title: "Docker und Podman"
parent: "AnsibleForms-Builder"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker und Podman
{: .no_toc }

Den Builder mit Docker, Docker Compose oder Podman betreiben
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Administratoren, die den Container des Builders von Hand starten.

---

## Docker

Der Builder betreibt sein eigenes rootless BuildKit, das zwei Sicherheitsoptionen braucht, um seine User-Namespaces anzulegen.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Einem Builder, der um Beitritt bittet, geben Sie ein eigenes Token von mindestens 16 Zeichen als `RTE_TOKEN`, und `RTE_JOIN_TOKEN`, um ihn sofort freizugeben. Das [README](https://github.com/ansibleforms/builder#readme) des Builders enthält denselben Befehl.

---

## Docker Compose

Dasselbe als Dienst, sein Arbeitsordner auf einem Volume, damit der Cache von BuildKit einen Neustart übersteht.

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

Podman als root startet den Builder mit demselben Befehl wie Docker, `podman run` statt `docker run`. Rootless Podman braucht zwei weitere Optionen: `--user 0` und `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Ein rootless Container lebt bereits in einem User-Namespace, in dem rootlesskit die untergeordneten IDs des Images nicht erneut abbilden kann. Deshalb läuft der Builder als root des Containers und startet sein buildkitd direkt. Dieser root ist die eigene, unprivilegierte ID des Host-Benutzers, und `--privileged` gewährt Capabilities nur im Namespace dieses Benutzers: Der Container erhält auf dem Host nicht mehr, als der Benutzer, der ihn startet, ohnehin hat. Sein buildkitd nutzt dann den Snapshotter `overlayfs` auf dem Arbeits-Volume; `BUILDKIT_SNAPSHOTTER` nennt einen anderen (`native` funktioniert überall, ist aber langsam, `fuse-overlayfs` braucht `--device /dev/fuse`). Der [Installer](../../installation/installer.html#a-builder) schreibt diese Optionen unter rootless Podman selbst.
