---
layout: default
title: "设置"
parent: "AnsibleForms 构建器"
nav_order: 5
translated_from: 48742da6fd1ff62030af7363fa4c8a296e0b99aa
---

# 设置
{: .no_toc }

构建器的环境变量，以及并行构建
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：构建器启动时读取什么，以及它同时运行多少个构建。

---

## 设置

每项设置都是构建器容器的一个环境变量；只有 `CONTROLLER_URL` 和 `RTE_TOKEN` 是必需的。

| 变量 | 它设置什么 |
|---|---|
| `CONTROLLER_URL` | 控制器的地址，即用户打开它时使用的地址 |
| `RTE_NAME` | 它在 **构建器** 下的名称（默认 `builder-<hostname>-<port>`） |
| `RTE_TOKEN` | 其凭据的令牌，至少 16 个字符 |
| `RTE_JOIN_TOKEN` | 仅用于未预先在 **构建器** 下添加的构建器：第一次时批准它的加入令牌 |
| `CONTROLLER_TLS_VERIFY` | `0` 接受控制器的自签名证书，仅限在一个受信任的网络中使用 |
| `NODE_EXTRA_CA_CERTS` | 一个 PEM 文件，包含签发控制器证书的 CA，用于私有 CA |
| `BUILDKIT_HOST` | 用于构建的另一个 BuildKit；为空时使用它自己的 rootless BuildKit |
| `BUILDKIT_SNAPSHOTTER` | 仅在 rootless Podman 下：其 buildkitd 的快照器（`overlayfs`）、`native` 或 `fuse-overlayfs` |
| `BUILDER_WORK_PATH` | 它的 spool、构建的文件和 BuildKit 的缓存（`/home/node/work`） |
| `BUILDER_MAX_JOBS` | 同时运行的构建数（1），在其页面的 **最大并发构建数** 保持不变时生效 |
| `HTTPS_PROXY`、`NO_PROXY` | 它连接控制器时使用的代理。构建的步骤（`apt-get`、`pip`、`ansible-galaxy`）不会获得它：它们需要自己的对外访问途径 |
| `PORT` | 它的 `/live` 和 `/ready`（8000） |
| `LISTEN_HOST` | `/live` 和 `/ready` 监听的地址（所有地址，`0.0.0.0`） |
| `LOG_LEVEL` | `debug`、`info`、`notice`（默认）、`warning` 或 `error` |

---

## 并行构建

默认情况下构建器一次只运行一个构建；其余构建作为运行中的作业等待空闲位置，超过 `RTE_QUEUE_MINUTES`（默认 60）后失败。要并行构建，可以添加构建器，或在 CPU、内存和磁盘充足的主机上，调高构建器 **设置** 选项卡（连接 > 构建器 > 该构建器）中的 **最大并发构建数**：每个构建都会拉取其基础镜像并安装其集合和软件包，另一种架构在 QEMU 下运行，慢得多。该字段显示 1，或构建器自己设置的 `BUILDER_MAX_JOBS`；在此保存的数字优先于 `BUILDER_MAX_JOBS`，并立即送达构建器，无需重启。

---

## 构建器的页面

**设置 > 连接 > 构建器** 中的构建器会在自己的页面中打开，顶部有 **测试连接**、**删除** 和 **保存**：

| 选项卡 | 内容 |
|---|---|
| 详情 | 其名称、描述、连接和版本，然后是 **已启用**：关闭时不会有构建交给它，但它保持连接 |
| 设置 | **最大并发构建数** |
| 凭据 | 它登录所用令牌所属的 AnsibleForms 凭据 |
| 构建 | 它运行过的构建，每个构建都带有其镜像、推送所用的引用及其状态；点击某一行会打开该构建的作业 |

构建会交给在线且正在运行的构建最少的构建器；没有构建器在线时，构建会被拒绝。
