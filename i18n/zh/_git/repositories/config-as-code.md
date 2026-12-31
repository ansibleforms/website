---
layout: default
title: "git 中的配置"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /config/
translated_from: 862f2f12fa5c02788878f9cc8411e025cfd0ee3b
---

# git 中的配置
{: .no_toc }

把所有设置保存在 git 仓库中，双向读写
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向希望在 git 中审查 AnsibleForms 的设置、用户和连接并对其进行版本控制的管理员，从 7.8.0 起可用。

---

## 用途类型

仓库的**用途**步骤（在其向导中，以及在其页面的**用途**选项卡上）说明应用从中获取什么。这些类型分组在六个标题下，每个标题带有其包含的类型数量，例如**设计器 (8)**。每种类型都有自己的复选框和一行简短说明，说明仓库为它包含什么；标题上的复选框会勾选或取消勾选该标题下所有可勾选的类型。

| 标题 | 用途类型（标志） |
|---|---|
| **设计器** | **类别**（`use_for_categories`）、**常量**（`use_for_constants`）、**表单**（`use_for_forms`）、**清单**（`use_for_inventories`）、**Playbook**（`use_for_playbooks`）、**工作流**（`use_for_workflows`）、**执行环境**（`use_for_rte`，自 7.9.0 起）、**凭据类型**（`use_for_credential_types`，自 7.15.0 起） |
| **作业** | **调度**（`use_for_schedules`） |
| **系统** | **常规**（`use_for_general`，也包括 **作业** 和 **安全** 页面的设置），以及（7.13 及之前位于 **连接** 下）**SSH**（`use_for_ssh`）、**聊天助手**（`use_for_chat_assistant`）和 **MCP**（`use_for_mcp`） |
| **外观** | **默认值**（`use_for_defaults`）、**徽标**（`use_for_logo`）、**图标**（`use_for_icon`）、**名称**（`use_for_name`）、**链接**（`use_for_links`）、**标签**（`use_for_labels`）、**公告**（`use_for_announcements`） |
| **访问** | **免责声明**（`use_for_disclaimer`）、**用户**（`use_for_users`）、**组**（`use_for_groups`）、**角色**（`use_for_roles`）、**委托**（`use_for_delegations`，自 7.12.0 起）、**LDAP**（`use_for_ldap`）、**SSO**（`use_for_sso`） |
| **连接** | **仓库**（`use_for_repositories`）、**凭据**（`use_for_credentials`）、**密钥库**（`use_for_secret_stores`）、**镜像仓库**（`use_for_registries`，自 7.9.0 起）、**数据库**（`use_for_databases`）、**运行器**（`use_for_runners`）、**通知**（`use_for_notifications`）、**Syslog**（`use_for_syslog`）、**追踪**（`use_for_tracing`，自 7.13.0 起） |

**表单**、**凭据类型**、**清单**、**Playbook**、**工作流**和**执行环境**可以在多个仓库上勾选。表单运行第一个 **Playbook** 仓库中的 playbook，除非它用 `playbookRepository` 指定自己的仓库。其他每种类型最多属于一个仓库，第二个仓库会被 API 和配置种子拒绝。由另一个仓库持有的类型显示为灰色的已勾选状态且不可用，其工具提示会指出该仓库：`Already managed by the "platform" repository`。

开启或关闭用途类型只能由管理员进行，与**URI**和**分支**一样（参见 [谁可以修改仓库](adding.html#who-may-change-a-repository)）。

---

## 仓库把它们保存在哪里

仓库可以把一种类型保存在任意名称、任意文件夹中的 YAML 文件里：文件的顶层键说明它包含哪种类型。该键是 `controller_` 加上类型的键：`controller_credentials:`、`controller_roles:`、`controller_defaults:`。只有执行环境使用另一个键 `runner_execution_environments:`。仓库中每个 `.yaml` 或 `.yml` 文件都会被查看，不论其深度，隐藏文件和文件夹除外。一个文件可以包含多种类型，一种类型也可以分散在多个文件中。

| 键 | 包含 |
|---|---|
| `controller_general:`、`controller_mcp:`、`controller_ssh:`、`controller_chat_assistant:`、`controller_defaults:`、`controller_logo:`、`controller_icon:`、`controller_name:`、`controller_links:` | 一个映射，用于应用只有一份的内容；最多只有一个文件给出它 |
| `controller_users:` | 用户列表，每个用户由其 `type`（省略时为本地）和 `username` 确定 |
| `controller_disclaimer:` | 版本列表，每个版本由其 `version` 确定 |
| `controller_approval_delegations:` | 委托列表，每个委托由其 `user` 和 `start` 确定 |
| `controller_roles:`、`controller_categories:`、`controller_constants:` | 角色和类别为列表，常量为一个映射：参见 [角色](roles.html)、[类别](categories.html)、[常量](constants.html) |
| `runner_execution_environments:` | [执行环境](../rte/designer.html)的列表，每个都按其 `name` 查找，该名称在各仓库之间唯一（7.10.0 之前为 `runner_rte:`，仍可读取） |
| `controller_credential_types:` | [自定义凭据类型](../credentials/custom-types.html)的列表，每个类型按其 `name` 查找，名称在所有仓库中唯一；自 7.15.0 起 |
| 其他所有 `controller_` 键 | 条目列表，每个条目由其 `name` 确定 |

对象在其类型内由名称确定，从不由文件确定：移到另一个文件的条目仍是原来的对象。普通键（`credentials:`、Galaxy requirements 文件的 `roles:`、变量文件的 `labels:`）不属于任何类型，应用从不读取也不写入它。表单从不是类型的文件；仓库未用于的类型的键保持不变，并在拉取输出中给出提示。

### 角色、类别和常量

这三项各自是一种用途类型，最多由一个仓库保存，并各有自己的页面：[角色](roles.html)、[类别](categories.html) 和 [常量](constants.html)。

每一项都从其仓库中在顶层给出其键的多个文件中读取，名称和文件夹任意；一个文件可以给出全部三项。每一项都可以分布在多个文件中，每个角色、类别或常量只给出一次：设计器会把类别和常量的文件显示在其编辑器旁，您可以在那里添加文件夹或文件，也可以删除文件。没有任何仓库保存的键保留在本地，位于其本地文件夹 [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH)、[`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) 或 [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH) 的文件中。`config.yaml`（自 7.11.0 起已弃用）中仍有的键会在启动时移到那里。

{: .note }
> 仓库以前的合并文件及其普通的 `roles:`、`categories:` 和 `constants:` 键，在 7.x 中仍会针对没有文件给出的键被读取：这自 7.8.0 起已弃用，8.0 中将不再读取，服务器日志、拉取输出和仓库页面都会说明这一点。请把每个键移到单独的文件中，例如由 `roles.yaml` 包含 `controller_roles:`。从 7.9.0 起，基础配置在启动时把其类别和常量交给各自的本地文件夹，并保留没有仓库保存的角色。

以前的**用于配置？**开关已不复存在：升级后的实例会把**角色**、**类别**和**常量**交给原先启用它的仓库。配置种子、仓库的 `controller_repositories:` 条目和 API 仍接受 `use_for_config` 作为这三项的已弃用别名，并给出警告。

---

## 双向：git 与应用

用于某种类型的仓库会在两个方向上与应用保持同步，实际运行的仍是应用的数据库。

| 方向 | 发生什么 |
|---|---|
| 从 git 到应用 | 每次拉取、克隆或重置仓库后，以及服务器启动时，都会读入其文件：新名称创建对象，更改的条目更改对象，删除的条目删除对象。重置之后，没有条目的对象则会保留在应用中，并与仓库解除关联 |
| 从应用到 git | 在应用中保存会写回该条目的文件：只写入更改的字段，保留文件的注释、其他键和其他条目。新对象添加到第一个给出该类型键的文件末尾，否则写入根目录下新建的以该类型命名的文件（`credentials.yaml`、`delegations.yaml`）；删除会移除其条目。这些都等待仓库的**推送** |

条目省略或有意删除的内容遵循两条规则，角色、类别和执行环境除外：

- 从列表条目中**删除的键**会恢复为新对象所获得的值；只有机密会保留。对于本身就是一个映射的类型，例如 `controller_defaults:`，文件省略的内容保持应用中的现状。
- 列表条目中的 **`state: absent`** 会删除其对象，与删除该条目的效果相同，重置之后也是如此。配置种子不接受它。

有些条目不会按原样应用，拉取输出会说明这一点：

| 条目 | 结果 |
|---|---|
| 无效 | 只拒绝该条目，并说明其位置和原因；同名对象保持原样，其他条目照常应用 |
| 两个条目同名 | 两者都被拒绝，并指出两处位置 |
| 引用了尚不存在的对象，例如运行器引用其凭据 | 等待，并在下次拉取该类型时重新读取 |
| 已移除，但其对象仍在使用中 | 拒绝：该对象会保留，直到不再被使用 |
| 在 git 中重命名 | 当文件中少了一个名称、出现一个新名称且其余不变时，会识别为重命名：对象保留其密钥以及使用它的内容 |
| 同时由[配置种子](../seed/)声明 | 不应用：种子的对象，或种子声明的页面字段，仍归种子所有 |

### 开启或关闭用途

保存开启或关闭了某种类型的仓库时，会先询问如何处理，并显示该更改将执行的操作。

| 更改 | 询问 | 执行的操作 |
|---|---|---|
| 开启 | **开启 凭据**：`将 platform 用于 凭据？` | 拉取仓库并读入其条目；两边都有的名称以 git 为准；应用的其他对象写入仓库，不含其密钥，等待**推送** |
| 关闭 | **关闭 凭据**：`不再将 platform 用于 凭据？` | 再拉取一次仓库，然后解除其对象的关联：它们保持原样留在应用中，git 中的文件保持不变 |
| 多项 | **更改用途**：`更改 platform 的用途？` | 一个询问，每种类型一个部分，通过**保存用途**确认 |

询问中还会列出保留在应用中的内容：配置种子的对象、以数据库模式[自行注册](../runners/list.html#registration-in-database-mode)的运行器，以及等待批准的对象。随后会有一条消息说明每种类型获取了什么，例如 `凭据：2 个从其文件读入，3 个已写入仓库（等待 Push），1 个被 git 替换，0 个保留在本应用中。`

### 拉取输出的内容

仓库的**显示上次拉取的输出**在 git 自己的输出之后，每种类型显示一行。

```
Credentials: 1 created, 2 updated, 0 deleted, 5 unchanged, 1 refused
Refused connections.yaml#ops-api: password must be an ${ENV} reference: a secret is never written plain in git
Renamed prod-db to main-db (its secrets kept)
Not in git, their secrets kept from the database: smtp-login
Waiting runners.yaml#rte-lab: waits for the credential 'rte-lab' (credential), not there yet (read again when it is pulled)
```

保存在仓库中的对象会在其页面上显示**仓库:platform**（其仓库的名称），工具提示中显示其条目所在的文件。保存该对象会写入该文件，仓库的**推送**会把它发送到 git。

---

## 密钥

git 从不保存明文密钥：条目的密钥字段只能是从环境中解析的 `${ENV}` 引用。密码、令牌、客户端密钥和私钥写成 `${SEED_RTE_TOKEN}` 的形式，与[配置种子](../seed/)中一样。包含明文密钥或引用未设置变量的条目会被拒绝，并在拉取输出中指出；引用服务器自身变量（`DB_*`、`ACCESS_TOKEN_*`、`ENCRYPTION_*`、`ADMIN_*`、`METRICS_TOKEN`、`RTE_JOIN_TOKEN` …）的条目也是如此。条目中省略的密钥会保留应用数据库中的那个，应用把自己的对象写入 git 时不含其密钥。

如果某个对象的条目以 `${ENV}` 引用给出密钥，在应用中为它输入密钥会被拒绝：请修改该变量，或修改 git 中的条目。如何在各平台上设置这些变量，参见[来自环境的密钥](../secrets-from-the-environment.html)。

---

## 设计器与这些文件

设计器不会触碰用途类型所拥有的文件，因此编辑表单从不会更改设置。对于给出其仓库所包含类型的键的文件，以及此类文件引用的图片，设计器从不列出、读取、写入或删除。它还拒绝写入内容会给出某个类型键的文件，加载表单时也从不把此类文件当作表单读取。

---

## 每种类型及示例

每种类型的条目采用配置种子的格式，因此种子项和仓库条目可以互换。[每种类型及示例](config-types.html)给出了每种类型的 YAML：

- [类别、常量和角色](config-types.html#categories-constants-and-roles){: #categories-constants-and-roles}
- [执行环境](config-types.html#execution-environments){: #execution-environments}
- [调度](config-types.html#schedules){: #schedules}
- [常规](config-types.html#general){: #general}
- [默认值、徽标、图标、名称和链接](config-types.html#defaults-logo-icon-name-and-links){: #defaults-logo-icon-name-and-links}
- [标签和公告](config-types.html#labels-and-announcements){: #labels-and-announcements}
- [免责声明](config-types.html#disclaimer){: #disclaimer}
- [用户和组](config-types.html#users-and-groups){: #users-and-groups}
- [审批委托](config-types.html#approval-delegations){: #approval-delegations}
- [LDAP 和 SSO](config-types.html#ldap-and-sso){: #ldap-and-sso}
- [仓库](config-types.html#repositories){: #repositories}
- [凭据、密钥库和数据库](config-types.html#credentials-secret-stores-and-databases){: #credentials-secret-stores-and-databases}
- [镜像仓库](config-types.html#registries){: #registries}
- [运行器](config-types.html#runners){: #runners}
- [已关闭](config-types.html#turned-off){: #turned-off}
- [SSH](config-types.html#ssh){: #ssh}
- [通知和 Syslog](config-types.html#notifications-and-syslog){: #notifications-and-syslog}
- [聊天助手和 MCP](config-types.html#chat-assistant-and-mcp){: #chat-assistant-and-mcp}
