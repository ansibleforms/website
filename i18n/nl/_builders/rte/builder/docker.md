---
layout: default
title: "Docker en Podman"
parent: "AnsibleForms-builder"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker en Podman
{: .no_toc }

De builder draaien met Docker, Docker Compose of Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor beheerders die de container van de builder met de hand starten.

---

## Docker

De builder draait zijn eigen rootless BuildKit, dat twee beveiligingsopties nodig heeft om zijn user namespaces te maken.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Geef een builder die vraagt om aan te sluiten een eigen token van minstens 16 tekens als `RTE_TOKEN`, en `RTE_JOIN_TOKEN` om meteen goedgekeurd te worden. De [README](https://github.com/ansibleforms/builder#readme) van de builder bevat hetzelfde commando.

---

## Docker Compose

Hetzelfde als een service, met zijn werkmap op een volume zodat de cache van BuildKit een herstart overleeft.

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

Podman als root draait de builder met hetzelfde commando als Docker, `podman run` in plaats van `docker run`. Rootless Podman heeft nog twee opties nodig: `--user 0` en `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Een rootless container leeft al in een user namespace, waar rootlesskit de ondergeschikte id's van het image niet opnieuw kan mappen. Dus draait de builder als de root van de container en start hij zijn buildkitd direct. Die root is de eigen, onbevoorrechte id van de gebruiker op de host, en `--privileged` geeft alleen capabilities binnen de namespace van die gebruiker: de container krijgt op de host niet meer dan de gebruiker die hem draait al heeft. Zijn buildkitd gebruikt dan de snapshotter `overlayfs` op het werkvolume; `BUILDKIT_SNAPSHOTTER` noemt een andere (`native` werkt overal maar is traag, `fuse-overlayfs` vraagt `--device /dev/fuse`). Het [installatieprogramma](../../installation/installer.html#a-builder) schrijft deze opties zelf onder rootless Podman.
