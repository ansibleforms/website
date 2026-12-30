---
layout: default
title: "升级"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# 升级
{: .no_toc }

把 AnsibleForms 迁移到更新的版本
{: .fs-6 .fw-300 }

---

面向正在运行实例的管理员：使用您安装时所用的方式，迁移到更新的版本。

---

## 本节内容

升级步骤取决于您安装 AnsibleForms 的方式。每种方式都有单独的页面介绍：

| 页面 | 涵盖内容 |
|---|---|
| [升级到 v7](../upgrade-7.html) | 迁移到 7 之前，仍在 6.5 上时需要修改的内容 |
| [使用安装程序](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`，适用于由安装程序完成或可由其接管的安装：备份、发行说明和回滚 |
| [Docker](docker.html) | 拉取新镜像，并用相同的设置重新创建容器 |
| [Docker Compose](docker-compose.html) | 拉取新镜像，并重启 docker-compose 项目 |
| [从源码安装](from-source.html) | 拉取新代码，重新构建并重启应用 |
| [Kubernetes](kubernetes.html) | 刷新 chart 仓库，并使用您的 values 运行 `helm upgrade` |

{: .note }
> **先备份** 升级前请先进行备份（**设置 → 备份**）。数据库 schema 会在新版本首次启动时升级，因此一旦出现问题，备份就是您的回滚点。从 7.3.0 起，worker 在从旧版本升级之前也会自行创建一个以版本命名的备份，除非 [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) 为 `0`。

您获得的版本取决于所运行的镜像标签：`latest` 跟随最新的主版本，而 `7` 之类的标签则停留在该主版本上。所有标签都列在 [镜像标签](../installation/#image-tags) 中。

---

## 从 7.13 到 7.14

7.14.0 按用途对设置进行分组，其中少数设置已取消或读取方式不同。无论采用哪种方式，升级后请检查以下内容：

* **移动的设置**：作业的设置有了自己的页面 **设置 > 系统 > 作业**，登录、令牌、HTTPS、标头和表达式的设置位于 **设置 > 系统 > 安全** 下。**SSH**、**聊天助手** 和 **MCP** 从 **连接** 移到了 **系统**。它们的值保持不变
* **控制台的日志级别**：控制台遵循 [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL)。如果 `LOG_CONSOLE_LEVEL`（未设置时为 `notice`）与它不同，`docker logs` 和 `kubectl logs` 显示的行会比以前多或少
* **作业输出的筛选条件**：其默认值是单词 `low`，不再是文本 `[low]`。您自己设置的值保持不变（参见 [跟踪作业](../jobs/following.html#follow-a-job)）
* **服务器日志的搜索**：它查找您输入的文本，不再是正则表达式

有四个变量不再读取。请从环境中移除它们：仍然设置的变量会在启动时写入日志，仓库的 `controller_general:` 中的变量会被跳过，并在拉取输出中写明：

| 变量 | 现在的情况 |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` 也是控制台的级别 |
| `JOBS_LIST_SIZE` | 作业列表分页显示所有作业 |
| `LOG_VIEW_LINES` | 服务器日志分页显示所有行 |
| `RTE_FILES_MAX_MB` | 发送给运行器的文件夹没有大小限制 |

已移动页面的旧地址无法找到，也不会重定向。请更改使用它们的书签和链接：

| 7.13 及之前 | 从 7.14.0 起 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security`，运行验证、要遮盖的 extravars 和用户的字段则为 `/settings/jobs` |
| `/settings/general/jobs` | `/settings/jobs`，文件夹则为 `/settings/general/folders` |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`、`/observability/memory`、`/observability/network` 和 `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## 回到旧版本

旧版本可以在已被新版本升级的数据库上启动，看起来也可能正常，但它不再能找到升级所迁移的全部内容。需要恢复什么取决于您要回到的版本：

| 回到 | 需要恢复的内容 | 原因 |
|---|---|---|
| 7.11.0 或更高版本 | 无 | 这些版本读取相同的数据库和文件 |
| 7.8.0 到 7.10.x | 备份中的 `config.yaml`，或整个备份 | 角色在 7.11.0 中、类别和常量在 7.9.0 中从 `config.yaml` 移到了各自的文件夹。缺少它们时没有表单，也没有作业能运行 |
| 7.7.x 或更早版本 | 整个备份 | 7.8.0 还改变了一次性调度保存其运行时间的方式，7.6.0 重命名了设置的一个列 |
| 6.5 | 整个备份 | AWX 连接、邮件设置和数据源定义已被迁移或不复存在，6.5 会显示其 schema 页面而不是表单 |

请使用升级 **之前** 创建的备份：您自己的备份，或 AnsibleForms 从 7.3.0 起在升级数据库之前自行创建的备份，其描述为 *Before the upgrade to* 加上新版本号。从 7.15.0 起，保留策略最终会删除后者，因此如果以后可能需要，请先下载它。在新版本上创建的备份，其中的 `config.yaml` 是空的。恢复整个备份时，备份之后保存的所有内容（包括作业）都会丢失。

以下三点适用于每种方式：

* **先清空数据库**，再加载备份：否则只有新版本才有的表会保留下来，并干扰下一次升级
* 回到 7.11.0 之前的版本时，在恢复 `config.yaml` 之后 **删除文件夹 `roles`**；回到 7.9.0 之前的版本时，还要删除 `categories` 和 `constants`，但在 7.9 和 7.10 中切勿删除，因为它们会使用这两个文件夹：旧版本会忽略要删除的文件夹，但下一次升级会使用它们，而不是您的 `config.yaml`
* 如果升级已把 MySQL 迁移到 9.7，请 **让 MySQL 保持在 9.7**：MySQL 8.4 会拒绝在 9.7 的文件上启动，而 AnsibleForms 的旧版本可以在 9.7 上运行

每种方式的步骤见其页面的 **回滚** 部分：[Docker Compose](docker-compose.html#roll-back)、[Docker](docker.html#roll-back)、[从源码安装](from-source.html#roll-back) 和 [Kubernetes](kubernetes.html#roll-back)。[安装程序](../installation/installer.html#load-a-backup-by-hand) 会在新版本没有响应时提供自己的回滚，它会恢复数据库，以及从安装程序 7.14.0 起，7.11.0 之前版本的 `config.yaml`。Kubernetes 上的外部数据库需要您自己恢复。
