---
layout: default
title: "作业操作"
parent: "作业"
nav_order: 4
translated_from: fd662da13d8f7120acac8e8f8accde8328da397f
---

# 作业操作
{: .no_toc }

运行、中止、重新运行、批准或拒绝以及删除作业
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 运行作业

每个作业都从表单开始。在**表单**页面打开表单，填写字段，然后按**提交**（分步说明参见[运行表单](../launching-a-form.html)）：

1. 表单在浏览器中验证，字段值被提交到服务器。
2. 服务器创建作业并返回其编号；表单的 [`onSubmit`](../forms/job-status-action.html) 动作随即运行。
3. 作业的输出显示在表单下方，每两秒刷新一次，直到作业结束。

作业也会出现在**作业**页面上，您可以稍后在那里跟踪它。

### 谁可以运行表单

如果用户拥有表单 `roles` 列表中的某个[角色](../repositories/roles.html)，就能看到并运行该表单。每个用户都拥有 `default` 角色，因此带有该角色的表单对所有能登录的人都可用。

### 提交之前

字段上方的工具栏提供了一些工具，每个工具只在您的角色允许时才显示：

| 按钮 | 作用 | 角色选项 |
|---|---|---|
| **历史记录** | 显示表单通常耗时、成功率及其最近的运行，从 7.14.0 起（参见[表单的历史记录](#form-history)） | 无 |
| **Extravars** | 在您填写字段时预览作业将收到的 extravars | `showExtravars` |
| **verbose** | 以详细模式运行作业 | `allowVerboseMode` |
| **check mode** | 以试运行方式运行作业，从 7.13.0 起（参见[检查模式](#check-mode)） | `allowCheckMode` |
| **从已保存项加载** | 用[保存的作业](stored-jobs.html)填充字段 | `allowStoredJobs` |
| **重新加载** | 重新加载表单，恢复其默认值 | 无 |

### 表单的历史记录

从 7.14.0 起，**收藏** 旁边的**历史记录**按钮会打开一张卡片，说明该表单以往运行的情况：

* **通常耗时**：最近 50 次成功运行的耗时中位数，从第一次成功运行起显示。暂停的时间和等待审批的时间不计算在内，自带审批的工作流也不计入。
* **成功率**：在作业保留的天数内（[`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS)），有多少次运行成功。
* **最近运行**：您可以看到的最近五次运行，每一次都链接到其作业，其余的可通过**在作业中查看所有运行**查看。没有 `showJobs` 的角色看不到它们。

这两个数值统计所有人的运行，不显示任何人的名字，也不包括[检查模式](#check-mode)下的运行。

### 检查模式

从 7.13.0 起，**verbose** 右侧的 **check mode** 开关以试运行方式运行表单：不做任何更改，输出会显示将会更改的内容的 diff。

* **适用范围**：**提交**、**稍后运行（一次性）** 和**调度（周期性）**，后者的每次运行都是试运行。multistep 的每个步骤和工作流的每个节点也是试运行，但项目节点仍会更新其仓库。
* **不适用的情况**：对于 Rundeck 和 Jenkins、AWX 的工作流模板、作业类型未启用 **Prompt on launch** 的 AWX 模板，以及非 Ansible 的 Semaphore 模板，该开关被禁用，并在工具提示中说明原因。如果仍然在这些情况下请求试运行，它会被拒绝或失败，绝不会变成真实运行。
* **由表单决定时**：带有 `check: true` 或 `__check__` 字段的表单不显示该开关。
* **如何识别**：作业页面显示**检查模式**徽章，作业列表在作业类型后加上 `(检查)`。

### 运行时的选择

表单可以通过声明一个使用保留名称的字段，让用户在运行时选择某些 Ansible 选项。这时该字段的值会覆盖表单自身的设置：

| 字段名 | 覆盖的内容 | 常用字段类型 |
|---|---|---|
| `__check__` | 检查模式，即不做任何更改的试运行 | `checkbox` |
| `__diff__` | 差异模式，显示将会更改的内容 | `checkbox` |
| `__limit__` | playbook 运行所针对的主机 | `text` 或 `enum` |
| `__tags__` | 要运行的标签 | `text` 或 `enum` |
| `__inventory__` | 清单 | `enum` |
| `__playbook__` 、 `__template__` | playbook，或 AWX / AAP 模板 | `enum` |

例如，一个提供试运行和主机限制的表单：

```yaml
fields:
  - name: __check__
    type: checkbox
    label: Dry run (check mode)
  - name: __limit__
    type: text
    label: Limit to these hosts
```

服务器只接受把这些名称声明为字段的表单所提供的值，因此来自 API 的运行无法自行添加它们。它们所覆盖的属性在 [Ansible 表单](../forms/ansible.html)和 [AWX 表单](../forms/awx.html)中介绍。从 7.13.0 起，`__check__: true` 是例外：对于没有该字段的表单，它请求[检查模式](#check-mode)。

### 什么会阻止运行

运行并不总是会立即变成一个正在运行的作业：

* **无效字段**：表单不会提交，每个未通过验证的字段都会显示原因。使用 [`disableSubmitWhenInvalid`](../forms/#disable-submit-while-a-field-is-invalid) 时，**提交**会一直被禁用，直到这些字段有效（从 7.13.0 起）。
* **运行验证**：当[运行验证](../launch-validation/)设置为 `enforce` 时，服务器会再次检查这些值，并拒绝违反表单规则的运行。
* **审批**：带有[审批点](../forms/approval.html)的表单会创建作业，作业随后以 `approve` 状态等待；参见[批准或拒绝作业](#approve-or-reject-a-job)。

作业结束时，表单的[通知](../notifications/jobs.html)会发送邮件和通道消息，其作业状态动作也会运行。

### 启动作业的其他方式

表单也可以在没有人按**提交**的情况下启动作业：

| 启动方 | 方式 | 页面 |
|---|---|---|
| 稍后运行或 cron 调度 | **提交**旁边的**稍后运行（一次性）** 或**调度（周期性）** | [调度](schedules.html) |
| 脚本或流水线 | 使用 API 令牌调用 `POST /api/v2/job` | [REST API 作业](../api/jobs.html) |
| AI 代理 | MCP 服务器的 `launch_job` 工具 | [MCP 工具](../mcp/tools.html) |
| 对话 | 聊天助手填写表单并运行它 | [聊天助手](../chat/) |
| 之前的作业 | 下文介绍的**重新运行** | [重新运行作业](#relaunch-a-job) |

---

## 中止作业

在列表的行菜单（⋮）中点击**中止**，或在作业页面上点击**中止作业**，可以停止状态为 `running` 或 `paused` 的作业。确认后，AnsibleForms 会把该作业标记为中止：

* **Playbook**：[AnsibleForms 运行器](../rte/runner/) 会停止作业的容器，Node 运行器则停止 playbook 的进程及其 fork，作业以 `aborted` 结束（`Playbook was aborted by the operator`）。仍在等待运行器的作业会在开始前被中止。
* **模板作业**（AWX、AAP、Ascender、Semaphore、Rundeck、Jenkins）：AnsibleForms 请求运行器取消或停止该作业，作业以 `aborted` 结束。当运行器拒绝时，输出会显示 `Abort request denied` ，随后是 `reverting abort request` ，作业继续运行。仍在队列中的 Jenkins 构建会被移出队列。
* **`workflow`**：正在运行的节点作业会被中止，不再启动任何内容（参见 [运行工作流](../workflows/running.html#abort)）。
* **`multistep`**：正在运行的步骤也会被中止，尚未开始的步骤会被跳过（`skipping: [Abort is requested]`），主作业以 `aborted` 结束。

您可以中止自己的作业；管理员，或者从 7.3.0 起角色设置了 `manageAllJobs` 的用户，可以中止任何作业。 `showAllJobLogs` 只让用户能看到其他用户的作业，而不能中止它们。

---

## 重新运行作业

在列表的行菜单（⋮）中点击**重新运行**，或在作业页面上点击**重新运行作业**，可以从已结束的作业启动一个新作业。对于任何不是 `running` 或 `paused` 、也不在等待审批的作业，只要用户的角色设置了 `allowJobRelaunch` 角色选项，就会提供此操作。在作业页面上，**重新运行作业**是一个普通按钮；当作业提供第二种选择，即[在失败的主机上](#relaunch-on-the-failed-hosts)或[从失败的节点](#relaunch-from-the-failed-node)重新运行时，它会像表单的**提交**一样，变成带下拉箭头的拆分按钮。按钮的主体部分始终是完整的重新运行，而列表的行菜单只提供完整的重新运行。

对话框提供：

* **重新运行**：用作业运行时的值再次运行，以您的名义作为一个新作业。
* **详细模式**：以详细模式重新运行；拥有 `allowVerboseMode` 角色选项时显示。
* **重新运行前编辑值**，然后点击**编辑并重新运行**：打开预填了作业值的表单，这样您可以在提交前修改它们。

从 7.13.0 起，以[检查模式](#check-mode)运行过的作业在重新运行时也是试运行，**编辑并重新运行**会打开已开启 **check mode** 的表单：在那里关闭它即可真实运行表单。

执行环境的构建只能从其作业页面重新运行，并且需要的是 `allowRteBuild` 角色选项。

重新运行还要求表单允许重新运行（ `allowRelaunch` ，默认为 true），并且作业是**您自己的**，除非您是管理员，或者从 7.3.0 起拥有 `manageAllJobs` ；在 7.2 及之前可以重新运行任何作业的 `showAllJobLogs` ，现在已不再可以。从 7.12.0 起，当表单不允许重新运行、已不存在或对您不可用时，按钮呈灰色，鼠标悬停时会说明原因。重新运行如何根据表单规则进行检查，以及为什么带有密码字段的表单可能会拒绝重新运行，请参阅[重新运行](../launch-validation/relaunching.html)。

### 在失败的主机上重新运行

从 7.7.0 起，在部分主机上失败的作业可以只在这些主机上再次运行，其他主机不受影响。

此时**重新运行作业**的下拉箭头提供**在所有主机上**（即完整的重新运行）和**在失败的主机上 (N)**，其中 N 是任务失败或无法连接的主机数。以下类型的已结束作业提供此选项：

| 作业 | 失败主机的来源 | 重新运行方式 |
|---|---|---|
| AnsibleForms 运行器上的 playbook | 其[事件](following.html#recorded-events)中的 recap，没有时取输出中的 `PLAY RECAP` | 一个仅限于这些主机的新作业 |
| AWX、AAP 或 Ascender 上的作业模板 | 该运行器上作业的主机摘要 | 在作业运行过的运行器上，使用该产品自身的失败主机重新运行 |

只在一台主机上运行的作业，或在所有主机上都失败的作业，仍然显示普通按钮：在其失败主机上重新运行就等于完整的重新运行。被 `ignore_errors` 放过或被 `rescue` 处理的失败不计算在内。Jenkins、Semaphore 和 Rundeck 作业、工作流和多步骤作业，以及工作流的节点作业，不会在失败的主机上重新运行。

重新运行是一个新作业，其值与来源作业相同：

* **主机**：仅限失败的主机，且在作业自身的 limit 范围内；对重新运行再次重新运行时，仍限于上一次的主机。
* **检查**：与完整的重新运行相同的审批、运行验证和权限。
* **对话框**：确认前会列出这些主机，不提供**重新运行前编辑值**。
* **作业页面**：**重新运行自**链接到该作业，**重新运行起点**显示**失败的主机**，**重新运行的主机**显示其数量；将鼠标悬停在上面可查看主机名称。
* **输出**：以类似 `ok: [Re-run of job 42 on its 2 failed host(s): web07, web19]` 的一行开头。

名称会被 Ansible 当作模式解读的失败主机，例如含有 `*`、`~` 或 `[` 的名称，会被排除在重新运行之外，输出中会有一行 `[WARNING]` 说明这一点。在 AnsibleForms 运行器上，主机以 limit 文件的形式传给 `ansible-playbook`，每行一台主机，因此含有逗号或冒号的主机名仍然是一台主机。

### 从失败的节点重新运行

从 7.7.0 起，失败的工作流作业可以从失败的节点再次运行，并保留之前节点已完成的工作。

此时**重新运行作业**的下拉箭头提供**从第一个节点**（即完整的重新运行）和**从失败的节点**。提供此选项的工作流作业如下：

| 工作流作业 | 从失败的节点 |
|---|---|
| AnsibleForms [工作流](../workflows/) | 成功的节点会被沿用，运行从失败的节点开始 |
| Ascender 工作流作业 | 在作业运行过的运行器上，使用 Ascender 自身的失败节点重新运行 |
| AWX 或 AAP 工作流作业 | 不提供：只有完整的重新运行 |
| [多步骤](../forms/multistep.html)作业（已弃用） | 不提供：只有完整的重新运行 |

新作业经过与完整的重新运行相同的审批、运行验证和权限，其页面在**重新运行自**中显示原作业，在**重新运行起点**中显示**失败的节点**，并显示其**待处理的节点**。AnsibleForms 工作流何时提供此选项以及沿用哪些内容，请参阅[运行工作流](../workflows/running.html#relaunch-from-the-failed-node)。

### 使用预填数据重新运行

**编辑并重新运行**会用 `prefillJobId` URL 参数打开表单，您也可以在自己的链接中使用该参数：

```text
https://af.example.com/form/new-virtual-machine?prefillJobId=61
```

表单会加载作业 `61` 保存的字段值，并显示 `Form pre-filled with data from previous job #61` 。提交后会启动一个新作业，和其他运行一样经过检查。预填遵循与重新运行相同的规则：

* **密码字段从不保存**，因此从不会被预填：请重新输入。常量也不会保存。
* 需要 `allowJobRelaunch` 角色选项，并且作业必须是您自己的（或者您是管理员，或拥有 `manageAllJobs` ）。
* 设置了 `allowRelaunch: false` 的表单不能重新运行，也不能预填：

```yaml
- name: New Virtual Machine
  type: ansible
  playbook: create-vm.yaml
  allowRelaunch: false
```

在开始保存字段值之前的作业无法预填，表单会改为显示错误：

```text
No saved form data found for job <id>. This job may have been created before the relaunch feature was enabled.
```

---

## 批准或拒绝作业

带有[审批点](../forms/approval.html)的作业会停在 `approve` 状态并等待。从 7.3.0 起，只有其启动者、其审批人以及可以查看所有作业的用户才能在列表中看到它。

用**审核审批**进行答复：点击作业所在的行、使用其行菜单，或使用作业页面上的按钮。它提供给管理员和该作业的审批人：审批所指定的角色，以及从 7.12.0 起所指定的组、用户及其[代理人](../profile/approvals/delegating.html)。对话框显示已填入作业值的审批消息、表单、作业 ID、启动者和启动时间，适用时还显示目前已有的批准和过期时间。

* **批准**：作业继续，状态恢复为 `running` ，除非它还需要其他审批人批准或还有下一阶段。
* **拒绝**：作业以 `rejected` 结束，其输出记录 `rejected by <username>` 。在[工作流](../workflows/running.html#approvals)中只有审批节点失败，工作流会继续。

从 7.12.0 起，您可以添加备注，也可以从 Slack 或从 Teams、Telegram 或邮件中的消息答复：参见[答复审批](../profile/approvals/answering.html)，其中还说明了谁不能批准自己的作业。

等待审批的作业不能在作业页面上重新运行或删除；请先批准或拒绝它。

---

## 删除作业

在列表的行菜单（⋮）中点击**删除**，或在作业页面上点击**删除作业**，确认后会删除作业及其输出。删除多步骤作业时也会删除其各个步骤。要一次删除多个作业，请在列表第一列勾选它们，然后点击上方的**删除 (n)**。您可以删除自己的作业。管理员以及从 7.3.0 起拥有 `manageAllJobs` 角色选项的用户可以删除任何作业； `showAllJobLogs` 不再可以。设置了 `allowJobDeletion: false` 的角色不能删除任何作业，连自己的也不行，这样作业历史就能保持完整。在作业页面上，作业正在运行或正在中止时（管理员和 `manageAllJobs` 除外）以及等待审批时，该按钮会被隐藏；在列表中，对于您不能删除的作业，菜单项和复选框会显示为灰色。
