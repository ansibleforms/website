---
layout: default
title: How a job runs
nav_order: 1
permalink: /run/
---

# How a job runs
{: .no_toc }

From a launched form to a container of a runtime environment's image
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For administrators: where the jobs of AnsibleForms run, and the three parts of this section that take them there.

---

## From a form to a container

A launched form becomes a job, and the job takes three steps from the controller to the playbook it runs:

1. **The controller** : it checks the form, stores the job and hands it to a runner, the one the form names or its type's default
2. **The runner** : AnsibleForms' own runner for playbooks and workflows, or AWX, AAP, Ascender, Jenkins, Rundeck or Semaphore
3. **The container** : AnsibleForms' runner starts a container of a runtime environment's image for the job, removed at its end

The controller runs no playbook itself. The Node runner, deprecated, runs every playbook in its own container instead, whose image
is then the runtime environment, and a runner of another product runs its templates and jobs as that product does.

---

## In this section

Each group of this section covers one of those parts:

| Group | What it covers |
|---|---|
| [Runners](../runners.html) | The types of runner, adding one and approving one that asks to join, and a runner's settings |
| [AnsibleForms runner](../rte/runner/) | AnsibleForms' own runner: its modes and settings, on Docker, Podman or Kubernetes, and several of them |
| [Runtime environments](../runtime-environments.html) | What a job's image holds, defining one in the Designer, the builder, the registries |
