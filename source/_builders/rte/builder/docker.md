---
layout: default
title: Docker and Podman
parent: AnsibleForms builder
nav_order: 2
---

# Docker and Podman
{: .no_toc }

Run the builder with Docker, Docker Compose or Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators who start the builder's container by hand.

---

## Docker

The builder runs its own rootless BuildKit, which needs two security options to make its user namespaces.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

For a builder that asks to join, give it a token of its own of at least 16 characters as `RTE_TOKEN`, and `RTE_JOIN_TOKEN` to be approved at once. The builder's [README](https://github.com/ansibleforms/builder#readme) holds the same command.

---

## Docker Compose

The same as a service, its work folder on a volume so BuildKit's cache survives a restart.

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

Podman as root runs the builder with the same command as Docker, `podman run` in place of `docker run`. Rootless Podman needs two more options: `--user 0` and `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

A rootless container already lives in a user namespace, where rootlesskit cannot map the image's subordinate ids again. So the builder runs as the container's root and starts its buildkitd directly. That root is the host user's own unprivileged id, and `--privileged` grants capabilities only inside that user's namespace: the container gets no more on the host than the user who runs it already has. Its buildkitd then uses the `overlayfs` snapshotter on the work volume; `BUILDKIT_SNAPSHOTTER` names another one (`native` works anywhere but is slow, `fuse-overlayfs` needs `--device /dev/fuse`). The [installer](../../installation/installer.html#a-builder) writes these options itself under rootless Podman.
