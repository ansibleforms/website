---
layout: default
title: "Docker e Podman"
parent: "Builder AnsibleForms"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker e Podman
{: .no_toc }

Correr o builder com Docker, Docker Compose ou Podman
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Para administradores que arrancam o contentor do builder à mão.

---

## Docker

O builder corre o seu próprio BuildKit sem root, que precisa de duas opções de segurança para criar os seus user namespaces.

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Para um builder que pede para aderir, dê-lhe um token próprio de pelo menos 16 caracteres como `RTE_TOKEN`, e `RTE_JOIN_TOKEN` para ser aprovado de imediato. O [README](https://github.com/ansibleforms/builder#readme) do builder tem o mesmo comando.

---

## Docker Compose

O mesmo como serviço, com a sua pasta de trabalho num volume para que a cache do BuildKit sobreviva a um reinício.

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

O Podman como root corre o builder com o mesmo comando que o Docker, `podman run` em vez de `docker run`. O Podman sem root precisa de mais duas opções: `--user 0` e `--privileged`.

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

Um contentor sem root já vive num user namespace, onde o rootlesskit não consegue voltar a mapear os ids subordinados da imagem. Por isso o builder corre como o root do contentor e arranca o seu buildkitd diretamente. Esse root é o id sem privilégios do próprio utilizador do host, e `--privileged` só concede capacidades dentro do namespace desse utilizador: o contentor não recebe no host mais do que o utilizador que o corre já tem. O seu buildkitd usa então o snapshotter `overlayfs` no volume de trabalho; `BUILDKIT_SNAPSHOTTER` indica outro (`native` funciona em qualquer lado mas é lento, `fuse-overlayfs` precisa de `--device /dev/fuse`). O [instalador](../../installation/installer.html#a-builder) escreve estas opções por si com o Podman sem root.
