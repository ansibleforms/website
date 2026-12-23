---
layout: default
title: "作业类型"
parent: "作业"
nav_order: 2
translated_from: 0a57b7541d1d9fd6cd8f4ec11c5e08b51082782b
---

# 作业类型
{: .no_toc }

作业的种类，以及每种作业运行的内容
{: .fs-6 .fw-300 }

---

作业类型取决于启动作业的表单的 `type` 。列表按下面的方式显示它，作业页面则以标记显示，例如 **Playbook** 或 **AWX**：

| 显示的类型 | 运行的内容 |
|---|---|
| `playbook` | 在 AnsibleForms 运行器上运行的 Ansible playbook；7.10.0 之前显示为 `ansible` ，REST API 仍使用该名称 |
| `awx` | AWX 上的作业模板或工作流模板 |
| `aap` | AAP 上的作业模板或工作流模板 |
| `ascender` | Ascender 上的作业模板或工作流模板 |
| `semaphore` | Semaphore UI 上的模板 |
| `rundeck` | Rundeck 上的作业 |
| `jenkins` | Jenkins 上的作业 |
| `workflow` | 一个[工作流](../workflows/)，其 playbook 节点作为其下的独立作业运行 |
| `multistep` | 已弃用，请使用 `workflow` ：一系列步骤，每个步骤都作为主作业下的独立作业记录 |
| `build` | [执行环境](../rte/designer.html)的构建，从设计器而不是从表单启动 |

模板作业以 `awx` 作业的形式保存（在 REST API 中也是如此），并显示其所运行的运行器类型，无论表单如何称呼它：在 AAP 运行器上运行的 `awx` 类型表单会显示 `aap` 。

表单方面的内容请参阅 [Ansible 表单](../forms/ansible.html)、[AWX 表单](../forms/awx.html)、[工作流表单](../forms/workflow.html)和 [多步骤表单](../forms/multistep.html)。
