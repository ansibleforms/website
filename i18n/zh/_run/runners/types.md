---
layout: default
title: "运行器类型"
parent: "连接运行器"
nav_order: 1
translated_from: a51f0cf8caa776f4ccfff84e89d4aef90d0bd6fb
---

# 运行器类型
{: .no_toc }

运行器可以是哪些产品，以及它们的地址和登录方式
{: .fs-6 .fw-300 }

**类型** 步骤为每个产品提供一个选项，并各附一条提示；AnsibleForms 的提示为 *AnsibleForms 自带的运行器，用于 playbook 和工作流*。AAP 和Ascender 保存为类型为 `awx` 的运行器，并带有产品标识（`aap` 或 `ascender`），配置种子也使用这种方式：

| 类型 | URI 示例 | 项目 | 认证方式 |
|---|---|---|---|
| AnsibleForms | `https://rte-vmware:8000` | | 该运行器的 `RTE_TOKEN` |
| AAP | `https://aap.example.com/api/controller/v2` | | API 令牌，或用户名和密码 |
| Ascender | `https://ascender.example.com/api/v2` | | API 令牌，或用户名和密码 |
| AWX | `https://awx.example.com/api/v2` | | API 令牌，或用户名和密码 |
| Jenkins | `https://jenkins.example.com` | 作业所在的文件夹（可选） | 用户及该用户的 API 令牌 |
| Rundeck | `https://rundeck.example.com` | 项目名称 | 用户的 API 令牌 |
| Semaphore | `https://semaphore.example.com` | 项目 ID，即 `/project/<id>` 中的数字 | 用户的 API 令牌 |

AWX、AAP 或 Ascender 的地址包含其 API 路径：`/api/v2`，AAP 2.5 及更高版本为 `/api/controller/v2`。[AnsibleForms 运行器](../rte/runner/) 让每个作业在各自的容器中运行；已弃用的 [Node 运行器](../rte/run.html)，即以 `AF_ROLE=rte` 启动的 AnsibleForms 镜像，则在它自己的容器中运行所有作业。
