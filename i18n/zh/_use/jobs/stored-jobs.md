---
layout: default
title: "保存的作业"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /schedules/stored-jobs.html
translated_from: 1248471eb46b5348a8f63682528fb9870ae9b98c
---

# 保存的作业
{: .no_toc }

保存表单的数据，以便以后再次加载
{: .fs-6 .fw-300 }

---

面向反复填写同一表单的所有人：什么是保存的作业，以及它不是什么。

---

## 什么是保存的作业

保存的作业是以某个名称保存的表单值，供以后填写表单时使用。它不是作业，在您加载它并提交表单之前，不会运行任何内容。如果要在指定时间运行表单，请改为创建[调度](schedules.html)。

保存需要角色选项 `allowStoredJobs`（参见[角色选项](../repositories/role-options.html)）。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [保存和加载](stored-jobs/storing.html) | 保存表单的值，并在以后用它们重新填写表单 |
| [保存的作业页面](stored-jobs/managing.html) | 查找、更改、打开和删除保存的作业 |
| [最后使用与运行记录](stored-jobs/runs.html) | 保存的作业最后一次使用的时间，以及从它启动的作业 |
| [何时删除](stored-jobs/removal.html) | 在指定日期、未使用若干天后，或从不 |
