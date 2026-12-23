---
layout: default
title: "调度"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# 调度
{: .no_toc }

稍后运行表单，或按 cron 或 rrule 运行，以及管理所有调度
{: .fs-6 .fw-300 }

---

面向希望表单无需本人在场即可运行的所有人：什么是调度，以及谁可以创建调度。

---

## 什么是调度

调度会自动运行一个表单，使用创建调度时的值：在指定时间运行一次，或反复运行。每次运行都是一个普通的[作业](./)，有自己的状态和输出。

您可以从表单创建调度，使用**提交**旁边的箭头，也可以在**作业 > 已计划**下创建。您可以做什么取决于您的[角色选项](../repositories/role-options.html)：

| 角色选项 | 它允许什么 |
|---|---|
| `allowPlannedJobs` | **稍后运行**：为自己计划表单的一次运行 |
| `allowScheduledJobs` | 创建、查看和更改所有调度，包括一次性和周期性的调度：管理员级别的选项（参见[警告](schedules/creating.html#the-form-actions)） |

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [调度表单](schedules/creating.html) | 直接从表单安排稍后运行或反复运行 |
| [调度页面](schedules/list.html) | 所有调度的列表，以及每个调度的页面 |
| [时间与结束](schedules/timing.html) | 按 cron、按重复规则或只运行一次，以及何时停止 |
| [调度如何运行](schedules/running.html) | 队列、运行时所用的用户身份，以及它生成的作业 |
| [计划的运行](schedules/planned-runs.html) | “稍后运行”的作用：以计划者的身份运行一次表单 |
| [在 git 和 API 中](schedules/as-code.html) | 保存在 git 仓库中的调度，以及它们在 API 中的字段 |
