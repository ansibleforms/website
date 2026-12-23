---
layout: default
title: Form types
nav_order: 2
has_children: true
has_toc: false
---

# Form types
{: .no_toc }

What a form launches, and the properties of each type
{: .fs-6 .fw-300 }

---

For form authors: a form's `type` says what it launches and which [runner](runners.html) the job goes to. The [common properties](forms/common.html) apply to every type.

---

## In this section

Each topic has a page of its own:

| Page | What it covers |
|---|---|
| [Ansible forms](forms/ansible.html) | Properties specific to `type: ansible` |
| [AWX forms](forms/awx.html) | Properties specific to `type: awx` |
| [Semaphore forms](forms/semaphore.html) | Properties specific to `type: semaphore`, which runs a Semaphore template |
| [Rundeck forms](forms/rundeck.html) | Properties specific to `type: rundeck`, which runs a Rundeck job |
| [Jenkins forms](forms/jenkins.html) | Properties specific to `type: jenkins`, which builds a Jenkins job |
| [Workflow forms](forms/workflow.html) | Properties specific to `type: workflow`, which runs a [workflow](workflows/) |
| [Multistep forms](forms/multistep.html) | Properties specific to `type: multistep`, deprecated in favour of `workflow` |

Which runner a job runs on is described under [Where a form runs](forms/#where-a-form-runs).
