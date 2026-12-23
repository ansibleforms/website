---
layout: default
title: Editing in the designer
nav_order: 3
---

# Editing in the designer
{: .no_toc }

Draw a workflow, and try it without running anything
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## The Workflows section

**Designer > Workflows** lists the workflow files in a file explorer, with the YAML, Visual and Preview tabs of every [designer](../designer/) section.

- **New workflow** in the toolbar creates a workflow file, with an empty workflow to start from.
- **YAML** shows the file as it is written. Comments and the order of the keys are kept by the other tabs too.
- **Visual** draws each workflow of the file as a graph, with its name and description under it. A file with two workflows shows both, one under the other, each with **Remove workflow**.
- **Preview** is a dry run of the workflow: see [Trying it out](#trying-it-out).

Problems are listed above the graph, each with a link that opens the YAML on its line: a link to a node that does not exist, a loop, a playbook, inventory, credential, runner or repository that the designer does not know.

---

## The graph

The graph reads from left to right, from **START** to the last nodes. Each node shows its identifier and, under it, what it runs; the links are coloured by what makes them fire, as the legend inside the graph says: on success, on failure, always and, from 7.12.0, on condition. Hovering a conditional link shows its condition.

- **Click START** to add a first node: a node without a parent, which runs as soon as the workflow starts.
- **Click a node** to edit it.
- **Click a link** to change what makes it fire, with the condition of a conditional one, or to remove it.

---

## Adding a node

A new node is added with a wizard. Click START for a first one, or a node and, on its **Runs next** tab, a button under **Link to a new node:**: **On success**, **On failure**, **Always** or **On condition**.

1. **What it runs**: the node's identifier, **Runs** (what kind of node it is and, for a playbook node, where it runs) and what it runs: a playbook or a template or job, a workflow, an approval, or a repository. An approval has its **Timeout (seconds)**, **Required approvals** and **On timeout**; the others the condition (**Runs when**) and **Values from** (see [AnsibleForms' own keys](file.html#ansibleforms-own-keys) and [Where a node runs](#where-a-node-runs)).
2. **How it runs**, for a node that runs a playbook, a template or a job: the run settings (see [the workflow file](file.html#run-settings)). They are, for a playbook node, the **Repository** its playbook runs from (with several playbooks repositories; **This workflow's repository (name)** is the one the workflow file is in), the inventory, the credentials, the limit, the tags, the verbosity, check and diff mode.
3. **Where it goes**: the node it runs after, on what, with the condition of a link **On condition**, and **All parents must converge**.

**Create** adds the node to the YAML.

---

## Where a node runs

**Runs** says what a node runs and where, in one list: **Playbook on an AnsibleForms runner**, **Template on AWX**, **Template on Semaphore**, **Job on Rundeck**, **Job on Jenkins**, then **Workflow**, **Approval** and **Repository pull**.

| Runs | The field under it | Runner |
|---|---|---|
| **Playbook on an AnsibleForms runner** | **Playbook**: a playbook of the designer | **The default runner**, or an AnsibleForms runner by name |
| **Template on AWX** (AAP and Ascender included) | **Template**: the template's name, typed | the AWX runners, each with its flavour |
| **Template on Semaphore** | **Template**: the template's name, typed | the Semaphore runners |
| **Job on Rundeck** | **Job**: the job's name, typed | the Rundeck runners |
| **Job on Jenkins** | **Job**: the job's name, typed | the Jenkins runners |

- **Playbook on an AnsibleForms runner** is always offered; the others only when the instance has a [runner](../runners.html) of that type.
- **Runner** lists only the runners of that type, the default one marked and preselected (or the first by name).
- Picking another place clears what the node runs, so it is chosen again.
- A node whose runner the designer does not know shows **Template or job on** that runner.

The workflow file does not change: such a node is a `job_template` node with a `runner:` (see [AnsibleForms' own keys](file.html#ansibleforms-own-keys)).

---

## Editing a node

Clicking a node opens its dialog, in four tabs, three for a node that runs no playbook, template or job:

| Tab | What it holds |
|---|---|
| **What it runs** | The identifier, **Runs**, what it runs, the runner of a playbook, template or job, **Runs when** and **Values from**; for an approval its timeout and its required approvals |
| **How it runs** | The run settings, with the **Repository** of a playbook node; credentials are picked from a list, each added as it is picked |
| **Runs after** | The links into the node, and **All parents must converge** |
| **Runs next** | The links out of it, with **Link to an existing node:** and **Link to a new node:** |

**Show in YAML** opens the YAML on the node, and **Remove node** removes it with its links. Every change is written to the YAML at once; **Save** saves the file.

---

## Trying it out

The **Preview** tab plays the workflow through without launching anything, by AWX's rules. Every node starts as a success. Click a node to make it fail, and click it again to make it succeed; the graph then shows which nodes would run, which would not run, and whether the workflow would fail. A conditional link starts as not matching; click it to switch it to **matches** and back. **Reset** makes every node succeed again.
