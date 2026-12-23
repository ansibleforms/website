---
layout: default
title: "安装和加入"
parent: "AnsibleForms 构建器"
nav_order: 1
translated_from: 191ae315b00f9db3a2974023d2f024902171a685
---

# 安装和加入
{: .no_toc }

安装构建器的三种方式，以及接纳它的三种方式
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：在主机上部署构建器，并将其连接到控制器。

---

## 安装

构建器主动连接控制器和它推送到的镜像仓库，无需任何东西访问它。可通过以下三种方式之一安装：

| 方式 | 说明位置 |
|---|---|
| 安装程序 | [构建器](../../installation/installer.html#a-builder)：`--role builder`，在 Docker、Podman、Kubernetes 上或直接在服务器上，BuildKit 作为 root 服务 |
| Helm chart | [Kubernetes 上的构建器](../../installation/kubernetes.html#a-builder-on-kubernetes)：chart 的构建器模式，`builder.enabled` |
| 手动 | [Docker](docker.html#docker)、[Docker Compose](docker.html#docker-compose) 或 [Podman](docker.html#podman) |

安装程序和 chart 会给构建器一个自己的令牌，让它请求加入，或用加入令牌加入：参见 [加入控制器](#joining-the-controller)。

---

## 加入控制器

控制器以三种方式之一接纳构建器，与 [运行器](../../runners/list.html#asking-to-join) 相同。

| 方式 | 做法 |
|---|---|
| 先添加 | 打开 **设置 > 连接 > 构建器** 并点击 **添加构建器**：为它指定名称和一个 AnsibleForms 凭据（列表下方的 **添加凭据** 可创建一个，令牌至少 16 个字符）。以该名称作为 `RTE_NAME`、凭据的令牌作为 `RTE_TOKEN` 启动构建器：它会立即连接 |
| 由管理员批准 | 以自己的名称和令牌启动的构建器会请求加入并等待。管理员在 **构建器** 下列表上方的提示中批准它，先核对显示的指纹与安装程序打印的指纹一致 |
| 使用加入令牌 | 用 `POST /api/v2/runner/jointoken` 创建的 [加入令牌](../../runners/list.html#join-tokens)（一个构建器用 `maxUses: 1`），作为 `RTE_JOIN_TOKEN` 提供：它在第一次时批准构建器。之后构建器用自己的 `RTE_TOKEN` 登录 |

从 7.12.0 起，等待批准的构建器也会计入页眉中的[铃铛](../../notifications/in-the-app.html#the-bell)，对能看到它们的用户显示。添加、批准和移除构建器需要管理员权限。

批准后，构建器用自己的 `RTE_TOKEN` 登录，控制器将其保存在构建器的凭据中：请把该令牌与构建器放在一起保管。
