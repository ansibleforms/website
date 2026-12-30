---
layout: default
title: "清理"
parent: "维护"
nav_order: 2
translated_from: fe829832120835fcc845a0225bf68610920d2180
---

# 清理
{: .no_toc }

因重启而中断的作业，以及已结束作业的保留时长
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## 已放弃的作业

正在运行的作业由启动它的 AnsibleForms 进程跟踪。当这种跟踪停止时，作业会被标记为 `abandoned` ：

* **启动时**，该进程在重启前跟踪的作业，以及 7 之前没有任何进程跟踪的作业，如果仍处于 `running` 或正在中止，就会被标记为已放弃；日志会显示 `Abandoned <n> jobs` 。停在某个审批处等待的工作流作业也会被标记。在 AnsibleForms 运行器上运行的作业不受影响：即使没有启动它的进程，它也会继续运行。
* **每分钟**，[系统任务](system-tasks.html)**释放已停止的节点**会把由另一个 AnsibleForms 进程或数据库模式的运行器跟踪、且该进程或运行器已停止响应 2 分钟的作业标记为已放弃；日志会显示 `Abandoned <n> jobs followed by a node that stopped answering` 。套接字模式的运行器有 [`RTE_QUEUE_MINUTES`](../customization/server.html#env_RTE_QUEUE_MINUTES)（默认 60）的时间重新连接，它重新连接时没有带回的作业会立即被标记为已放弃。保留了[检查点](pausing.html#resuming-after-a-runner-restart)的 playbook 则会被暂停。
* **每小时**，系统任务**结束被放弃的作业**会把开始于一天多以前、仍处于 `running` 且一天内没有写入任何输出的作业标记为已放弃。在 AnsibleForms 运行器上运行的作业在这里同样不受影响：该运行器重启时会自行处理其作业。

从 7.3.0 起，因重启或节点停止而被放弃的 AWX、AAP 或 Ascender 模板作业，如果是在过去 24 小时内开始的，会被重新接管：由一个 AnsibleForms 进程接手，再次在运行器上跟踪它，作业最终以运行器上实际发生的结果结束。其他运行器上的作业、playbook、工作流和多步骤作业仍保持已放弃状态。

从 7.14.0 起，已放弃的作业会为 `abandoned` 或 `any` 发送表单的[通知](../notifications/jobs.html#when-it-is-sent)，只发送一次，在被放弃 10 分钟或更久之后，且仅当它仍处于已放弃状态时。升级到 7.14.0 之前被放弃的作业、30 天没有动静的作业以及恢复的备份中已放弃的作业不会发送通知。

已放弃的 playbook 可能已部分运行。在重新运行之前，请检查受管主机；参见 [作业显示状态 abandoned](../troubleshooting.html#a-job-shows-the-status-abandoned)。

---

## 作业保留

已结束的作业会保留管理员在 [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) 中设置的天数。每晚的系统任务**删除旧作业**（在 2:30）会删除结束时间早于该天数的已结束作业，连同其输出和步骤一起删除。它只删除状态为 `success` 、 `failed` 、 `warning` 、 `aborted` 、 `rejected` 或 `abandoned` 的作业，因此正在运行的作业和等待审批的作业无论多旧都会保留。自 7.6.0 起默认值为 `90`（之前为 `0`），`0` 会保留所有作业。

从 7.14.0 起，每个[执行环境](../rte/designer.html)最近一次成功的构建作业也会保留，无论多旧：它保存着该环境的作业所用的镜像。只要该环境存在，手动删除该作业就会被拒绝：请先重新构建。其更早的构建和失败的构建与其他作业一样会被删除。7.13 及之前，该作业一旦消失，使用该环境的表单就会失败；请把这样的环境再构建一次。

这些时间是默认值：从 7.8.0 起，管理员可以在**作业 > 系统**下该任务的页面中修改它们，并在那里查看它的每次运行（参见[系统任务](system-tasks.html)）。从 7.9.0 起，还可以在那里关闭**删除旧作业**。
