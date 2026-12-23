---
layout: default
title: "Docker 和 Podman"
parent: "AnsibleForms 构建器"
nav_order: 2
translated_from: ad69cc971c623a28f017c5863b186bb464272014
---

# Docker 和 Podman
{: .no_toc }

使用 Docker、Docker Compose 或 Podman 运行构建器
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向手动启动构建器容器的管理员。

---

## Docker

构建器运行自己的 rootless BuildKit，它需要两个安全选项来创建用户命名空间。

```bash
docker run -d --name af-builder --restart unless-stopped \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

对于请求加入的构建器，给它一个至少 16 个字符的自己的令牌作为 `RTE_TOKEN`，并提供 `RTE_JOIN_TOKEN` 以便立即获得批准。构建器的 [README](https://github.com/ansibleforms/builder#readme) 中有相同的命令。

---

## Docker Compose

与上面相同，但作为服务运行，其工作目录放在卷上，使 BuildKit 的缓存在重启后保留。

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

以 root 运行的 Podman 使用与 Docker 相同的命令运行构建器，只需用 `podman run` 代替 `docker run`。rootless Podman 还需要两个选项：`--user 0` 和 `--privileged`。

```bash
podman run -d --name af-builder --restart unless-stopped --user 0 --privileged \
  --security-opt seccomp=unconfined --security-opt apparmor=unconfined \
  -e CONTROLLER_URL=https://forms.example.com \
  -e RTE_NAME=builder-1 -e RTE_TOKEN=<its credential's token> \
  -v af-builder:/home/node/work \
  ghcr.io/ansibleforms/ansibleforms-rte-builder:7
```

rootless 容器本身已位于一个用户命名空间中，rootlesskit 无法在其中再次映射镜像的从属 ID。因此构建器以容器的 root 运行，并直接启动它的 buildkitd。这个 root 就是主机用户自己的非特权 ID，`--privileged` 只在该用户的命名空间内授予能力：容器在主机上获得的权限不会超过运行它的用户已有的权限。随后它的 buildkitd 在工作卷上使用 `overlayfs` 快照器；`BUILDKIT_SNAPSHOTTER` 可指定另一个（`native` 到处可用但较慢，`fuse-overlayfs` 需要 `--device /dev/fuse`）。在 rootless Podman 下，[安装程序](../../installation/installer.html#a-builder) 会自行写入这些选项。
