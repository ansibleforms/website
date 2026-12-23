---
layout: default
title: "调度如何运行"
parent: "调度"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# 调度如何运行
{: .no_toc }

队列、运行时所用的用户身份，以及它生成的作业
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

面向管理员和 playbook 作者：调度到期时会发生什么。

---

## 到期时
{: #how-a-schedule-runs }

调度到期时会进入队列，服务器每 10 秒检查一次队列，并逐个启动排队的调度。

- **周期性**调度在上一次运行仍在排队或正在启动时，会跳过一次运行。它不会等待作业本身：如果作业的耗时超过两次运行的间隔，就会与下一次运行重叠。
- **一次性**调度在其时间之后一分钟内运行，然后被删除（如果**运行后删除**已关闭，则被关闭并保留），通过**立即运行**启动时也是如此。
- **状态**在作业已启动时为 `success` ，无法启动时为 `failed` 。 `success` 只表示作业已运行：请打开作业查看其最终结果。

用 `allowScheduledJobs` 创建的调度以内置用户 `Schedule Service` （类型 `schedule` ）运行，拥有 `admin` 角色。它可以运行任何表单，无论创建调度的人有何访问权限，其 extravars 中的 `ansibleforms_user` 描述的就是该用户。而[计划的运行](planned-runs.html)则以计划它的用户身份运行。

作业还会得到一个 `schedule` 对象，这样 playbook 就知道是调度启动了它：

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

其 `one_time_run` 是一次性调度运行的时间，周期性调度则为 `null`。它还包含调度的其他设置，例如 `enabled` 和 `repository`，以及 `run_at`：即 7.8.0 之前名称下的同一时间（已弃用，将在 8 中移除）。

---

## 表单发生变化时

调度按名称引用其表单，并在每次运行时按表单当时的定义运行。

- **表单被编辑**：下一次运行使用新的定义（playbook、模板、清单）以及调度中保存的extravars。表单不会被渲染，因此不会重新计算任何字段；请编辑调度的 extra vars 使其匹配。
- **表单被重命名或移除**：运行失败，**状态**变为 `failed` ，将鼠标悬停在**上次启动**上会显示 `Failed to launch: No such form '<name>'` 。请编辑调度并选择正确的表单，或者删除它。

---

## 作业历史中的调度作业

调度的每次运行都会创建一个普通作业，列在[作业](../)页面上，其用户为 `Schedule Service` ；如果是计划的运行，则为计划它的用户。`Schedule Service` 作业不属于创建调度的人，因此只有管理员和拥有 `showAllJobLogs` 的用户才能看到；计划的运行所产生的作业，其用户也能看到。调度的**运行记录**选项卡列出它启动的作业，其**已启动的作业**链接到最后一个。
