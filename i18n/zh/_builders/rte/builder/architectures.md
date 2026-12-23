---
layout: default
title: "amd64 和 arm64"
parent: "AnsibleForms 构建器"
nav_order: 4
translated_from: 368e6e0269d7fb5657955dab2717a99abcc1fcb5
---

# amd64 和 arm64
{: .no_toc }

在一台主机上为两种架构构建镜像
{: .fs-6 .fw-300 }

---

面向其作业在 amd64、arm64 或两者上运行的管理员。

执行环境的 `arch` 说明它为哪种架构构建：`all`（默认）为 amd64 和 arm64 构建一个镜像。构建器以原生方式构建其主机自身的架构；另一种架构通过 QEMU 模拟，主机需要注册一次：

```bash
docker run --privileged --rm tonistiigi/binfmt --install all
```

主机重启后请再次运行它，或让它随主机启动。当 pip 编译一个没有该架构 wheel 的包时，模拟构建会更慢，常常慢好几倍。没有 QEMU 时，需要它的构建会停止并说明原因：请把执行环境的 `arch` 设为主机自身的架构，或注册 QEMU。在 Kubernetes 上，请在构建器运行的节点上注册它。[原生构建器](../../installation/installer.html#a-native-builder) 完全不需要这些：它的 BuildKit 自带 QEMU 模拟器。
