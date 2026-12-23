---
layout: default
title: "更改密钥的值"
parent: "来自环境的密钥"
nav_order: 5
translated_from: 83313cb8242195321bb331afd8828acfeff08aa4
---

# 更改密钥的值
{: .no_toc }

为服务器提供新值，并让它使用该值
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：服务器只在启动时读取其环境，因此新值需要重启才能生效。

---

## 步骤

对于 git 仓库，重启后还需要拉取一次：

1. 在保存该值的地方更改它：密钥管理器、`Secret` 或文件。
2. [重启服务器](#restarting-the-server)。
3. 配置种子会在启动时应用。对于 git 仓库，请在仓库上使用 **拉取**，或等待其下一次拉取。

---

## 重启服务器

如何重启取决于服务器在哪里运行：

| 位置 | 命令 |
|---|---|
| Kubernetes | `kubectl rollout restart deployment/<name>` |
| Docker Compose | `docker compose up -d` |
| Docker 或 Podman | 删除容器并重新运行它：仅重启会保留旧的变量 |
| 原生安装 | `sudo systemctl restart ansibleforms` |

`Secret` 发生变化时，无论由谁更改，都不会重启将其作为变量读取的 pod。有多个应用节点时，请全部重启。
