---
layout: default
title: "表单类型"
nav_order: 2
has_children: true
has_toc: false
translated_from: c2d45fded2262eaace6f058e90fff1eddbd159d7
---

# 表单类型
{: .no_toc }

表单启动什么，以及每种类型的属性
{: .fs-6 .fw-300 }

---

面向表单作者：表单的 `type` 决定它启动什么，以及作业交给哪个[运行器](runners.html)。[通用属性](forms/common.html)适用于所有类型。

---

## 本节内容

每个主题都有单独的页面：

| 页面 | 涵盖内容 |
|---|---|
| [Ansible 表单](forms/ansible.html) | `type: ansible` 特有的属性 |
| [AWX 表单](forms/awx.html) | `type: awx` 特有的属性 |
| [Semaphore 表单](forms/semaphore.html) | `type: semaphore` 特有的属性，用于运行 Semaphore 模板 |
| [Rundeck 表单](forms/rundeck.html) | `type: rundeck` 特有的属性，用于运行 Rundeck 作业 |
| [Jenkins 表单](forms/jenkins.html) | `type: jenkins` 特有的属性，用于构建 Jenkins 作业 |
| [工作流表单](forms/workflow.html) | `type: workflow` 特有的属性，用于运行[工作流](workflows/) |
| [多步骤表单](forms/multistep.html) | `type: multistep` 特有的属性，已弃用，建议改用 `workflow` |

作业在哪个运行器上运行，参见[表单在哪里运行](forms/#where-a-form-runs)。
