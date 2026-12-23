---
layout: default
title: Job types
parent: Jobs
nav_order: 2
---

# Job types
{: .no_toc }

The kinds of job, and what each one runs
{: .fs-6 .fw-300 }

---

The job type follows the `type` of the form that started the job. The list shows it as below, the job's page as a badge such as **Playbook** or **AWX**:

| Type shown | What runs |
|---|---|
| `playbook` | An Ansible playbook, run on an AnsibleForms runner; shown as `ansible` before 7.10.0, as the REST API still names it |
| `awx` | A job template or workflow template on AWX |
| `aap` | A job template or workflow template on AAP |
| `ascender` | A job template or workflow template on Ascender |
| `semaphore` | A template on Semaphore UI |
| `rundeck` | A job on Rundeck |
| `jenkins` | A job on Jenkins |
| `workflow` | A [workflow](../workflows/), whose playbook nodes run as jobs of their own under it |
| `multistep` | Deprecated, use `workflow`: a sequence of steps, each recorded as a job of its own under the main job |
| `build` | The build of an [execution environment](../rte/designer.html), started from the designer and not from a form |

A template job is stored as an `awx` job (in the REST API too) and shown with the kind of runner it ran on, whatever the form called it: a form of type `awx` that runs on an AAP runner shows `aap`.

See [Ansible forms](../forms/ansible.html), [AWX forms](../forms/awx.html), [Workflow forms](../forms/workflow.html) and [Multistep forms](../forms/multistep.html) for the form side.
