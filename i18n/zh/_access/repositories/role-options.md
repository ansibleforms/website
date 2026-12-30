---
layout: default
title: "角色选项"
parent: "角色"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# 角色选项
{: .no_toc }

角色允许其成员做什么，以及多个角色的选项如何组合
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员：[角色](roles.html) 的每个选项、它允许什么，以及没有角色另行规定时谁拥有它。

---

## 选项

角色的 `options` 为其成员打开或关闭各项功能。角色页面将它们分为五组显示，每个选项都有一个 (i)，说明它提供什么，其文字与个人资料的 **权限** 视图中显示的相同：

| 选项 | 允许用户 | 默认值 |
|---|---|---|
| **设置** | | |
| `showSettings` | 查看和修改所有设置页面；服务器日志和备份有各自的选项 | 仅管理员 |
| `showAppearanceSettings` | 修改外观设置，但不能修改其他设置（从 7.3.0 起） | 关 |
| `showAccessSettings` | 在自身权限范围内管理用户、组、委托和免责声明，但不能修改其他设置（从 7.13.0 起） | 关 |
| `showConnectionsSettings` | 管理连接设置（凭据、运行器等）以及 SSH、聊天助手和 MCP，但不能修改其他设置（从 7.3.0 起） | 关 |
| `allowBackupOps` | 备份和恢复数据库 | 仅管理员 |
| **可观测性** | | |
| `showObservability` | 查看除两个日志之外的所有[可观测性页面](../observability/)，但不能查看设置（从 7.13.0 起） | 仅管理员 |
| `showLogs` | 查看服务器日志 | 仅管理员 |
| `showAuditLog` | 查看审计日志，但不能查看其他设置（从 7.3.0 起） | 仅管理员 |
| **设计器** | | |
| `showDesigner` | 查看和使用设计器 | 仅管理员 |
| `allowFormDesign` | 在设计器中编辑表单、类别和常量。没有它则为只读（从 7.3.0 起） | 开 |
| `designAllForms` | 在设计器中查看和编辑所有表单。没有它则只有用户角色的表单（从 7.5.0 起） | 开 |
| `allowPlaybookDesign` | 在设计器中编辑 playbook：保存、创建、删除和推送。没有它则为只读 | 开 |
| `designAllPlaybooks` | 在设计器中查看和编辑所有 playbook。没有它则只有用户的表单使用的，以及尚无表单使用的（从 7.5.0 起） | 开 |
| `allowWorkflowDesign` | 在设计器中编辑工作流：保存、创建、删除和推送。没有它则为只读 | 开 |
| `designAllWorkflows` | 在设计器中查看和编辑所有工作流。没有它则只有用户的表单使用的，以及尚无表单使用的（从 7.5.0 起） | 开 |
| `allowInventoryDesign` | 在设计器中编辑清单：保存、创建、删除和推送。没有它则为只读 | 开 |
| `allowVarsFileDesign` | 在设计器中编辑变量文件：保存、创建、删除和推送。没有它则为只读 | 开 |
| `allowRteDesign` | 在设计器中编辑 [执行环境](../rte/designer.html)。没有它则为只读（从 7.8.0 起） | 开 |
| `allowRteBuild` | 在 [构建器](../rte/builder.html) 上构建执行环境（从 7.8.0 起） | 仅管理员 |
| `manageBuilders` | 添加、修改、批准、拒绝和移除构建器（从 7.8.0 起）。在 7.14.0 之前，服务器只接受管理员执行这些操作 | 仅管理员 |
| **作业** | | |
| `showJobs` | 查看作业页面 | 开 |
| `showAllJobLogs` | 查看所有用户的作业，而不仅是自己的 | 仅管理员 |
| `manageAllJobs` | 中止、删除和重新运行所有用户的作业；删除和重新运行还需要下面的两个选项（从 7.3.0 起）。从 7.14.0 起，带有 `abortable: false` 的表单的作业只有管理员可以中止 | 仅管理员 |
| `showExtravars` | 查看表单和作业的 extravars | 开 |
| `showDebugButtons` | 查看表单上的调试按钮 | 开 |
| `showArtifacts` | 查看作业的工件：AWX 作业返回的内容，或 playbook 用 `set_stats` 收集的内容 | 开 |
| `allowVerboseMode` | 以详细模式运行作业 | 开 |
| `allowCheckMode` | 以[检查模式](../jobs/actions.html#check-mode)（试运行）运行作业（从 7.13.0 起） | 开 |
| `allowJobRelaunch` | 使用之前某次运行的表单数据重新运行作业 | 仅管理员 |
| `allowJobDeletion` | 删除作业：自己的作业，或在拥有 `manageAllJobs` 时删除所有用户的作业。没有它，作业历史将完整保留（从 7.3.0 起） | 开 |
| `allowScheduledJobs` | 在 **调度** 页面创建和管理周期性及一次性调度（参见下方警告） | 仅管理员 |
| `allowPlannedJobs` | 计划作业在设定的时间运行一次（**稍后运行**） | 开 |
| `allowStoredJobs` | 保存表单的数据，之后再加载 | 开 |
| `allowStoredJobsShare` | 与其他用户共享 [保存的作业](../jobs/stored-jobs.html)，他们从表单中加载它；它仍归共享者所有（从 7.5.0 起） | 仅管理员 |
| `allowStoredJobsViewAll` | 查看并加载其他用户共享的已保存作业（从 7.5.0 起） | 仅管理员 |
| `allowFileUploads` | 通过表单的文件字段上传文件（从 7.3.0 起） | 开 |
| `allowApprovalDelegation` | 在 [个人资料 > 审批](../profile/approvals/delegating.html) 中把自己的审批在一段时间内交给另一位用户（从 7.12.0 起） | 开 |
| **访问和集成** | | |
| `admin` | 成为管理员，与 `admin` 角色的成员一样：所有表单、设计器、设置和用户（从 7.6.0 起） | 关；`admin` 始终开，`default` 始终关 |
| `allowLogin` | 登录 AnsibleForms | 开 |
| `allowChat` | 使用 [聊天助手](../chat/)（在其启用时） | 开 |
| `allowMcp` | 从 AI 代理使用 [MCP 服务器](../mcp/)（在其启用时） | 该角色的 `allowChat` |
| `allowApiTokens` | 为脚本创建 [API 令牌](../profile/api-token.html)，有效期最长为实例允许的上限（从 7.3.0 起） | 仅管理员 |
| `extendedTokenExpiration` | 还可以创建永不过期的 API 令牌；需要 `allowApiTokens` | 关 |

---

## 包含其他选项的选项

有些选项包含其他选项，角色页面会将被包含的选项显示为已打开并呈灰色：

- **`showSettings`** 同时提供 `showAppearanceSettings`、`showAccessSettings`、`showConnectionsSettings`、`showObservability` 和 `showAuditLog`。
- **`manageAllJobs`** 同时提供 `showAllJobLogs`，因为要操作所有用户的作业就必须能看到它们。
- **设计相关选项** 只有在拥有 `showDesigner` 时才有意义，`extendedTokenExpiration` 只有在拥有 `allowApiTokens` 时才有意义。
- **`allowStoredJobsShare`** 和 **`allowStoredJobsViewAll`** 仅在有 `allowStoredJobs` 时才起作用。

在 7.2.0 及更早版本中，`showAllJobLogs` 还允许用户中止和删除其显示的作业；从 7.3.0 起，这需要 `manageAllJobs`。7.3.0 之前设置了 `extendedTokenExpiration` 但没有 `allowApiTokens` 的角色会获得 `allowApiTokens`，以便保留其令牌。

`designAllForms`、`designAllPlaybooks` 和 `designAllWorkflows` 对管理员始终开启；没有这些选项时设计器向用户显示什么，见 [受限的设计者](../designer/#limited-designers)。

`admin` 让角色的用户成为管理员，无论该角色叫什么：他们在登录时获得 `admin` 角色及其默认值。只有管理员可以为有成员的角色打开它，或向这样的角色添加成员；会让保存者失去管理员权限的角色保存会被拒绝。

---

## 多个角色如何组合

**仅管理员** 表示对拥有 `admin` 角色的用户打开，对其他所有人关闭。当用户匹配多个角色时，选项按如下方式合并：

- **在用户的各个角色之间**，只有当所有设置了该选项的角色意见一致时，选项才为打开：显式的 `false` 优先。`admin` 是例外：只要有一个角色授予它就足够。
- **`default` 角色** 补充用户其他角色都没有设置的选项，因此可以用它为所有人保存默认值。
- **任何地方都没有设置的选项** 采用表中的默认值。

`showExtraVars`（V 大写）可作为 `showExtravars` 的另一种写法；只要任一写法为 `false`，该选项就为关闭。

---

## 需要谨慎授予的选项

有两个选项的危害可能比其名称所暗示的更大，一个在于它授予的权限，另一个在于它收回的权限。

{: .warning }
> 请将 `allowScheduledJobs` 视为管理员级别的选项。调度不归创建它的用户所有：每个拥有该选项的用户都能看到并修改所有调度。调度还会以管理员权限运行任意表单，而不论创建者自身的访问权限如何。只将其授予您会像信任管理员一样信任的角色。

{: .warning }
> 在 `default` 角色上设置 `allowLogin: false`，会把其他角色没有设置 `allowLogin: true` 的所有用户都锁在外面，包括管理员。保存之前，请先在必须能够登录的角色上重新授予它。如果保存会关闭正在保存的管理员自己的登录或设置权限，应用会拒绝；但它不会为其他管理员做此检查，在 git 中所做的更改也不会做此检查。
