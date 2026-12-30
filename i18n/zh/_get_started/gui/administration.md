---
layout: default
title: "管理"
parent: "界面导览"
nav_order: 3
redirect_from:
  - /gui/settings.html
  - /gui/ldap-configuration.html
  - /gui/credential-manager.html
  - /gui/backups.html
  - /gui/restore.html
  - /gui/server-log.html
  - /gui/swagger-interface.html
translated_from: 6ec9ee75ea74b068a3176a6ea90526f731feaf60
---

# 管理
{: .no_toc }

设置菜单（系统、外观、访问和连接）以及可观测性页面
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 设置菜单

页眉中的 **设置** 会打开管理页面，这些页面在左侧菜单中分组为 **系统**、**外观**、**访问** 和 **连接**。每个条目只对拥有其页面所需角色选项的用户显示： **备份** 需要 `allowBackupOps`，其他所有页面需要 `showSettings`。从 7.3.0 起，有三个选项可以只打开其中一部分页面：

| 角色选项 | 打开的页面 |
|---|---|
| `showAppearanceSettings` | **外观** 页面 |
| `showAccessSettings` | **访问** 页面，**LDAP**、**SSO** 和 **凭据** 除外（从 7.13.0 起）；只能修改权限不超过用户自身的内容 |
| `showConnectionsSettings` | **连接** 页面，**Syslog** 和 **追踪** 除外，以及 **凭据**（从 7.15.0 起位于 **访问** 下）、**SSH**、**聊天助手** 和 **MCP**（从 7.14.0 起位于 **系统** 下）；仓库、密钥库和受保护的凭据仍只能由管理员修改 |

关于角色选项，参见 [角色](../repositories/role-options.html)。

---

## 列表和记录页面

从 7.3.0 起，设置中的列表和记录页面采用统一的布局，其控件位于标题下方单独的一行中：

| 部分 | 工作方式 |
|---|---|
| 搜索框 | 在每个设置页面和记录页面上，它都位于该行的最前面。输入一个词会同时筛选所有选项卡：匹配的字段、行或行内容显示在各自选项卡的名称下 |
| 每页条数 | 在选择每页条数之前，表格显示屏幕能容纳的行数：可选 10、20、50 或 100 |
| 列 | 每个有名称的列都可以排序，空单元格显示 `–`。从 7.1.0 起，拖动列标题右侧的线可调整其宽度；双击则恢复其自身的宽度 |
| **列** 按钮 | 显示或隐藏列。**另存为预设** 以一个名称把该选择保存在此浏览器中 |
| **导出 CSV** | 保存已勾选的行，未勾选任何行时则保存搜索后留下的所有行，并包含其全部列 |
| 复选框 | 只有在勾选行后可以执行某些操作时，行才带有复选框，行菜单（⋮）也提供相同的操作 |
| 行菜单 | 简短的标签，例如 **编辑** 和 **删除**。带有 **已启用** 列的列表会把它放在第一列，并在每个行菜单中根据情况提供 **启用** 或 **禁用** |

带有 **已启用** 列的列表包括 SSO 提供商、LDAP 目录、运行器、调度、通知通道、syslog 服务器、公告、标签以及免责声明的版本，自 7.9.0 起还有仓库、镜像仓库、凭据、密钥库、数据库和构建器，自 7.13.0 起还有追踪收集器。

---

## 系统

实例本身：其设置、备份，以及从 7.14.0 起的 SSH 密钥、聊天助手和 MCP 服务器。

| 页面 | 用途 |
|---|---|
| **常规** | 服务器的环境变量，分布在各个选项卡中，从 7.14.0 起为 **服务器**、**数据库**、**文件夹**、**保留期限**、**备份**、**Git**、**YTT** 和 **日志**。其中不包括由其他页面修改的变量（**作业**、**安全**、**MCP**、**聊天助手**、[系统任务](../jobs/system-tasks.html)）以及只能由环境设置的变量，例如 `OTEL_*`。参见 [环境变量](../customization/)。 |
| **作业** | 从 7.14.0 起，作业如何运行以及启动时允许做什么，分为以下选项卡：**启动**、**输出**、**限制**、**上传** 和 **AWX / Ascender**。7.13 及之前，这些设置位于 **常规** 中。参见 [功能](../customization/features.html)。 |
| **备份** | 创建、还原和删除数据库和设计器本地文件夹的备份。参见 [备份](../production/backups.html)。 |
| **SSH** | 应用连接 git 时所用的密钥对，以及已知主机。7.13 及之前位于 **连接** 下。参见 [SSH](../repositories/authentication.html#ssh-with-the-generated-key)。 |
| **安全** | 自 7.14.0 起，保护实例的规则，分为以下选项卡：**登录**、**令牌**、**HTTPS**、**标头** 和 **表达式**。7.13 及之前，这些设置位于 **常规** 中。参见 [安全变量](../customization/security.html)。 |
| **聊天助手** | 聊天助手的 AI 提供商。7.13 及之前位于 **连接** 下。参见 [聊天助手](../chat/)。 |
| **MCP** | 供 AI 代理使用的 MCP 服务器。7.13 及之前位于 **连接** 下。参见 [MCP](../mcp/)。 |

![设置 > 常规](../assets/screenshots/settings.jpg)

### 备份

备份列表，包括每晚备份和手动备份：**创建备份** 立即创建一个备份，行菜单中有 **打开**、**下载**、**还原** 和 **删除**。从 7.11.0 起，**导入备份** 可导入已下载的备份，无论来自本主机还是其他主机。

![设置 > 备份](../assets/screenshots/backups.jpg)

### 还原

**还原** 会显示备份包含的内容，然后进行还原；**恢复前先创建新备份（推荐）** 默认处于勾选状态。

![还原备份](../assets/screenshots/restore.jpg)

---

## 外观

实例对所有人呈现的样子，以及它显示的消息。

| 页面 | 用途 |
|---|---|
| **默认值** | 未自行选择的用户所使用的主题、语言、表单视图、时区、日期格式和菜单宽度。参见 [默认值](../appearance.html#defaults)。 |
| **品牌** | 从 7.12.0 起，一个页面包含三个选项卡：应用的[名称](../appearance.html#name)、页眉中的[徽标](../appearance.html#logo)和浏览器标签页中的[图标](../appearance.html#icon)。 |
| **链接** | 设计器链接、从 7.14.0 起的可观测性链接，以及页眉中您自己的链接和菜单。参见 [链接](../appearance.html#links)。 |
| **标签** | 徽标旁边的标签，例如 PRODUCTION 和 EU。参见 [标签](../appearance.html#labels)。 |
| **公告** | 页眉下方的消息，每条从其开始时间显示到结束时间。参见 [公告](../announcements.html)。 |

---

## 访问

谁可以登录，以及登录后可以做什么。

| 页面 | 用途 |
|---|---|
| **免责声明** | 每个用户需接受一次的条款，以及谁接受了哪个版本。参见 [免责声明](../disclaimer.html)。 |
| **用户** | 本地用户，以及 LDAP 和单点登录用户。参见 [用户和组](../users-and-groups.html)。 |
| **组** | 本地组，以及 LDAP 和单点登录组。参见 [用户和组](../users-and-groups/local-group.html)。 |
| **角色** | 角色：谁拥有它们以及它们允许做什么。参见 [角色](../repositories/roles.html)。 |
| **委托** | 有人不在时由谁代为审批，从 7.12.0 起。参见 [管理委托](../profile/approvals/managing.html)。 |
| **LDAP** | 使用 LDAP 目录或 Active Directory 登录。参见 [LDAP](../authentication/ldap.html)。 |
| **SSO** | 使用 Entra ID 或 OpenID Connect 提供商进行单点登录。参见 [身份验证](../authentication/)。 |
| **凭据** | 表单、playbook 和连接所使用的账户和密钥。7.14 及之前位于 **连接** 下。参见 [凭据](../credentials.html)。 |

![访问 > LDAP，主目录](../assets/screenshots/ldap.jpg)

![访问 > 凭据，凭据的登录选项卡](../assets/screenshots/credentials.jpg)

---

## 连接

AnsibleForms 访问的系统，以及登录这些系统所用的凭据。

| 页面 | 用途 |
|---|---|
| **仓库** | 表单和 playbook 所来自的 git 仓库。参见 [Git 仓库](../repositories/)。 |
| **镜像仓库** | 执行环境推送到的容器镜像仓库，自 7.9.0 起。参见[镜像仓库](../registries.html)。 |
| **密钥库** | 可以从中读取凭据的 HashiCorp Vault 和 CyberArk。参见 [密钥库](../secret-stores/)。 |
| **数据库** | 表单查询的数据库，各自带有其凭据。参见[数据库](../databases.html)。 |
| **运行器** | 作业运行的地方：用于 playbook 的 AnsibleForms 运行器，以及用于模板的 AWX 等。参见 [运行器](../runners.html)。 |
| **构建器** | 构建执行环境镜像的构建器，自 7.9.0 起。参见 [AnsibleForms 构建器](../rte/builder.html)。每个构建器的 **设置** 选项卡设置其 **最大并发构建数**。 |
| **通知** | SMTP 服务器、Slack、Microsoft Teams、Telegram 和 Webhook。参见 [通知通道](../notification-channels.html)。 |
| **Syslog** | 接收服务器日志、审计日志或两者的 syslog 服务器。参见 [Syslog](../production/logs.html#syslog)。 |
| **追踪** | 接收每个作业 OpenTelemetry 追踪的收集器，自 7.13.0 起。参见 [追踪](../production/tracing.html)。 |

---

## 可观测性

实例的运行状况以及实例上发生过什么，从 7.13.0 起位于页眉的 **可观测性** 下。以下页面为 7.14.0 的页面；参见 [可观测性页面](../observability/)。

| 页面 | 显示内容 |
|---|---|
| [**摘要**](../observability/summary.html) | 需要关注的事项、某个时段的作业以及系统状态一览 |
| [**作业**](../observability/jobs.html) | 当前已计划、正在运行和等待中的作业，以及在某个时段内结束的作业 |
| [**拓扑**](../observability/topology.html) | 控制器节点、运行器和构建器，以及各自的连接方式 |
| [**状态**](../observability/status.html) | 实例及其所依赖系统的健康状况 |
| [**洞察**](../observability/insights.html) | **表单运行**、**主机变更**、**主机失败** 和 **审批**：最近几天的总体情况 |
| [**资源**](../observability/resources.html) | **计算**、**内存**、**网络** 和 **存储**：服务器使用的资源 |
| [**连接**](../observability/connections.html) | **仓库**、**运行器**、**构建器** 和 **通知**：它们是否正常工作并跟得上需求 |
| [**审计日志**](../observability/audit-log.html) | 谁修改了什么，以及是否被允许 |
| [**服务器日志**](../production/logs.html) | 服务器自身的日志，用于故障排查 |

### 服务器日志

标题旁所选时段的日志行，打开时为今天，最新的在最前，写入时会持续跟踪显示。卡片和图表统计错误和警告，点击图表中的某一天只显示那一天。搜索框在日志行中查找文本，**导出 CSV** 保存找到的行。参见 [服务器日志页面](../production/logs.html#the-server-log-page)。

![可观测性 > 服务器日志](../assets/screenshots/logs.jpg)

---

## API 文档

帮助菜单（页眉中的问号）中的 **API 文档** 链接到 REST API 的 Swagger UI，地址为 `/api/v2/docs`。参见 [API](../api/)。

![Swagger 界面](../assets/screenshots/swagger.jpg)
