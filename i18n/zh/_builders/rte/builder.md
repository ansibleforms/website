---
layout: default
title: "AnsibleForms 构建器"
nav_order: 1
has_children: true
has_toc: false
translated_from: 684ff8237c7efdac3c9cbbac6a0586f60816a259
---

# AnsibleForms 构建器
{: .no_toc }

运行构建器，由它构建设计器的执行环境
{: .fs-6 .fw-300 }

---

## 它是什么

AnsibleForms 构建器是一个独立的小产品 [ansibleforms/builder](https://github.com/ansibleforms/builder)，随 AnsibleForms 的每个版本以相同版本号发布。它像运行器一样在 **设置 > 连接 > 构建器** 下添加，并以其名称和令牌主动连接控制器。有人构建执行环境时，控制器写出它的 Dockerfile，把构建交给一个在线的构建器，并附上为该构建器密封的镜像仓库登录信息和签名密钥。构建器用 BuildKit 构建镜像、推送镜像，需要时为其签名，并把构建日志作为一个作业流式发回 **作业** 页面。

它推送到执行环境指定的镜像仓库，即 [连接 > 镜像仓库](../registries.html) 中的一个，使用该镜像仓库的地址和其凭据的登录信息。镜像仓库的 **TLS 检查** 关闭时，它推送和签名时不检查镜像仓库的证书，适用于自签名证书。

构建器需要支持执行环境的控制器，即 AnsibleForms 7.9.0 或更高版本。它从不读取控制器的数据库和仓库，也不运行任何 playbook。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| <span id="installing-it"></span><span id="joining-the-controller"></span>[安装和加入](builder/installing.html) | 安装构建器的三种方式，以及接纳它的三种方式 |
| <span id="docker"></span><span id="docker-compose"></span><span id="podman"></span>[Docker 和 Podman](builder/docker.html) | 使用 Docker、Docker Compose 或 Podman 运行构建器 |
| <span id="kubernetes"></span>[Kubernetes](builder/kubernetes.html) | 使用 Helm chart 在集群中运行构建器 |
| <span id="amd64-and-arm64"></span>[amd64 和 arm64](builder/architectures.html) | 在一台主机上为两种架构构建镜像 |
| <span id="settings"></span>[设置](builder/settings.html) | 构建器的环境变量，以及并行构建 |
| <span id="troubleshooting"></span>[故障排查](builder/troubleshooting.html) | 构建器各条消息的含义，以及需要检查的内容 |
