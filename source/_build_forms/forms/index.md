---
layout: default
title: Form files
nav_order: 1
has_children: true
has_toc: false
permalink: /forms/
---

# Form files
{: .no_toc }

Define the forms your users fill in
{: .fs-6 .fw-300 }

---

## Disable Submit while a field is invalid

By default **Submit** can always be pressed, and a field that fails its validation then stops the launch. From 7.13.0 `disableSubmitWhenInvalid: true` shows **Submit** disabled for as long as a visible field fails, and its tooltip names the fields (`Invalid or missing: Reason`).

```yaml
- name: Node maintenance
  type: ansible
  playbook: maintenance.yaml
  disableSubmitWhenInvalid: true
  fields:
    - name: reason
      type: text
      label: Reason
      required: true
```

- The menu next to **Submit** (schedule, run later, store) is disabled with it.
- While an expression or a query is being evaluated, the button stays as it was.
- In a [wizard](wizard.html) the **Submit** of the last step looks at every step that is shown and not skipped.
- In the Designer it is the **Disable Submit while invalid** switch, among the form's options on the **Visual** tab.

The [reference](ansible.html#ansible_disableSubmitWhenInvalid) of the property has an example that blocks a run while a conflicting process is running.

---

For form authors: how forms are written in YAML, where they are loaded from, and the properties of each form type.

Forms are the core of AnsibleForms. Each form is a web interface that collects user input and, with that data, runs an Ansible playbook, an AWX, AAP or Ascender template, a Semaphore template, a Rundeck or Jenkins job, or a [workflow](../workflows/).

Forms are defined in YAML files in the forms folder. Each YAML file contains either a single form or a list of forms, and subfolders can be used to organize them.

**VIDEO**: [Create your first form](https://www.youtube.com/watch?v=lIhYZ9Et5Ic)

---

## Understanding Form Structure

Every form in AnsibleForms is configured with a set of properties. **[Common properties](common.html)** lists the properties that apply to all form types; the type-specific pages describe the additional ones.

---

## How forms are loaded

AnsibleForms loads forms from the following locations:

1. **FROM REPOSITORIES** : all repositories with the "use for forms" switch enabled (multiple repositories are supported)
   - Forms from all enabled repositories are merged automatically.
   - Each repository is first checked for a `forms/` subfolder.
   - If no `forms/` subfolder exists, the repository root is used.
   - Forms created in the designer and not pushed yet are kept in a staging folder ([`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH)) and loaded with them.

2. **FROM LOCAL FOLDER** : the local `forms/` folder ([`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH)), when no repository has "use for forms" enabled

{: .warning }
> **Note:** When "use for forms" is enabled on multiple repositories, all their forms are merged. Form names must be unique across repositories to avoid conflicts.

---

## Forms for some versions

A form can say which versions of AnsibleForms it is for, with `appVersion`, a version range as npm writes them. A version outside the range does not load the form: no tile, no launch, no relaunch or schedule. Without it, a form is for every version. *(added in 7.9.0)*

| `appVersion` | for |
|---|---|
| `>=7.9` | 7.9 and later |
| `<8` | versions before 8.0 (a form being retired) |
| `7.9.x` | any 7.9 |
| `7.9.2` | exactly 7.9.2 |
| `>=7.5 <7.9` | from 7.5, before 7.9 |
| `7.8.x \|\| >=7.10` | one or the other |

A release candidate counts as its release: `7.9.0-rc.12` is `7.9.0`.

### The same form, twice

A form name can be defined more than once when each copy is for other versions, so one set of forms serves several AnsibleForms versions. The copy for the running version is loaded, the others are not. A copy with `appVersion` wins over a copy without. Copies whose ranges share a version are duplicates, as before: the first one read is used.

```yaml
# first : the versions before 7.9 load this copy, and skip the other
- name: Create VM
  type: ansible
  roles: [default]
  playbook: create_vm.yaml
  fields: []
# 7.9 and later : this copy
- name: Create VM
  type: ansible
  appVersion: ">=7.9"
  roles: [default]
  playbook: create_vm.yaml
  fields: []
```

Versions before 7.9 do not know `appVersion` and reject a form that has it. For them, keep a copy **without** `appVersion` and put it **first**, in an earlier file or higher in the same file: they load it and skip the other copy as a duplicate.

The Designer shows every copy, its range next to its name. A copy that is not for the version running is not validated by it, since it cannot know what another version accepts: you can edit and save it, with a warning that nothing checks it.

---

## Where a form runs

A form's type decides the kind of [runner](../runners.html) its job runs on: an AnsibleForms runner for `ansible`, an AWX runner for `awx`, `aap` and `ascender`, and a runner of its own type for `semaphore`, `rundeck` and `jenkins`.

- `runner: <name>` on the form picks a runner of that type by name; without it, the job runs on the default runner of the type.
- A runner disabled under **Connections > Runners** fails the job, whether the form names it or it is the default. The job never falls back to another runner.
- When one of the user's [roles](../repositories/roles/fields.html) lists `runners`, the job may only run on a runner such a role lists, or it is refused. Roles without the list do not limit it, and an admin is never limited.

---

## In this section

The following pages describe the form properties in detail:

| Page | What it covers |
|---|---|
| [Form types](../form-types.html) | The properties of each form type, from Ansible playbooks to workflows |
| [Common properties](common.html) | Properties that apply to all form types (`name`, `description`, `appVersion`, `help`, `type`, `fields`) |
| [Categories](../repositories/categories.html) | Group the forms on the Forms page |
| [Constants](../repositories/constants.html) | Values every form can reuse |
| [Wizard](wizard.html) | Split a form's input across multiple pages (works on top of any executable form type) |
| [Subform](subform.html) | Subforms use only the common properties |
| [Approval Points](approval.html) | Pause a job until it is approved (`approval`) |
| [Notifications](../notifications/jobs.html) | Send emails and channel messages on job status or events (`notifications`), in the Notifications section |
| [Job Status Actions](job-status-action.html) | Act on the form when a job changes status (`onSubmit`, `onSuccess`, ...) |
