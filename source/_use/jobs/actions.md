---
layout: default
title: Job actions
parent: Jobs
nav_order: 4
---

# Job actions
{: .no_toc }

Launch, abort, relaunch, approve or reject, and delete a job
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Launch a job

Every job starts from a form. Open it from the **Forms** page, fill in the fields and press **Submit** (step by step on [Launching a form](../launching-a-form.html)):

1. The form is validated in the browser, and the field values are posted to the server.
2. The server creates the job and returns its number; the form's [`onSubmit`](../forms/job-status-action.html) actions run.
3. The job's output appears under the form and refreshes every two seconds until the job ends.

The job also appears on the **Jobs** page, where you can follow it later.

### Who can launch a form

A form is listed, and can be launched, for users who have one of the [roles](../repositories/roles.html) in its `roles` list. The `default` role, which every user has, makes a form available to everyone who can sign in.

### Before you submit

The bar above the fields offers a few tools, each shown only when your role allows it:

| Button | What it does | Role option |
|---|---|---|
| **History** | Shows how long the form usually takes, how often it succeeds and its last runs, from 7.14.0 (see [Form history](#form-history)) | none |
| **Extravars** | Previews the extravars the job will receive, as you fill in the fields | `showExtravars` |
| **verbose** | Runs the job in verbose mode | `allowVerboseMode` |
| **check mode** | Runs the job as a dry run, from 7.13.0 (see [Check mode](#check-mode)) | `allowCheckMode` |
| **Load from store** | Fills the fields from a [stored job](stored-jobs.html) | `allowStoredJobs` |
| **Reload** | Loads the form again, with its default values | none |

### Form history

From 7.14.0 the **History** button, beside **Favourite**, opens a card that says how the runs of the form went:

* **Usually takes**: the median time of its last 50 successful runs, shown from the first one. The time a run was paused or waited for an approval does not count, and a workflow with approvals of its own is left out.
* **Success rate**: how many of its runs succeeded, over the days jobs are kept ([`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS)).
* **Last runs**: the last five you may see, each leading to its job, and **See all runs in Jobs** for the rest. A role without `showJobs` does not see them.

The two figures count everyone's runs, without naming anyone, and leave out the runs in [check mode](#check-mode).

### Check mode

From 7.13.0 the **check mode** switch, right of **verbose**, runs the form as a dry run: nothing is changed, and the output shows the diff of what would change.

* **Where it applies**: to **Submit**, **Run later (one-time)** and **Schedule (recurring)**, where every run of the schedule is then a dry run. Every step of a multistep and every node of a workflow is a dry run too, but a project node still updates its repository.
* **Where it does not**: the switch is disabled, with the reason as its tooltip, for Rundeck and Jenkins, AWX workflow templates, AWX templates without **Prompt on launch** for the job type, and Semaphore templates that are not Ansible's. A dry run asked there anyway is refused or fails; it never becomes a real run.
* **When the form decides**: a form with `check: true` or a `__check__` field does not show the switch.
* **How to recognize one**: the job's page shows a **Check mode** badge, and the jobs list adds `(check)` to the job type.

### Choices at launch time

A form can let its users pick some Ansible options when they launch it, by declaring a field with a reserved name. The value of the field then overrides the form's own setting:

| Field name | Overrides | Typical field type |
|---|---|---|
| `__check__` | Check mode, a dry run that changes nothing | `checkbox` |
| `__diff__` | Diff mode, which shows what would change | `checkbox` |
| `__limit__` | The hosts the playbook runs on | `text` or `enum` |
| `__tags__` | The tags to run | `text` or `enum` |
| `__inventory__` | The inventory | `enum` |
| `__playbook__`, `__template__` | The playbook, or the AWX / AAP template | `enum` |

For example, a form that offers a dry run and a host limit:

```yaml
fields:
  - name: __check__
    type: checkbox
    label: Dry run (check mode)
  - name: __limit__
    type: text
    label: Limit to these hosts
```

The server only accepts these names from a form that declares them as fields, so a launch from the API cannot add them on its own. The properties they override are described with [Ansible forms](../forms/ansible.html) and [AWX forms](../forms/awx.html). From 7.13.0 `__check__: true` is the exception: on a form without that field, it asks for [check mode](#check-mode).

### What can stop a launch

A launch does not always become a running job straight away:

* **Invalid fields** : the form is not submitted, and each field that fails its validation shows why. With [`disableSubmitWhenInvalid`](../forms/#disable-submit-while-a-field-is-invalid), **Submit** is disabled until they are valid (from 7.13.0).
* **Launch validation** : with [launch validation](../launch-validation/) set to `enforce`, the server checks the values again and refuses a launch that breaks the form's rules.
* **Approval** : a form with an [approval point](../forms/approval.html) creates the job, which then waits in status `approve`; see [Approve or reject a job](#approve-or-reject-a-job).

When the job ends, the form's [notifications](../notifications/jobs.html) send their mails and channel messages, and its job status actions run.

### Other ways to start a job

A form can also start a job without a person pressing **Submit**:

| Started by | How | Page |
|---|---|---|
| Run later or a cron schedule | **Run later (one-time)** or **Schedule (recurring)** next to **Submit** | [Schedules](schedules.html) |
| A script or a pipeline | `POST /api/v2/job` with an API token | [REST API jobs](../api/jobs.html) |
| An AI agent | The MCP server's `launch_job` tool | [MCP tools](../mcp/tools.html) |
| A conversation | The chat assistant fills in the form and launches it | [Chat assistant](../chat/) |
| An earlier job | **Relaunch**, below | [Relaunch a job](#relaunch-a-job) |

---

## Abort a job

**Abort** in the row's menu (⋮) of the list, or **Abort job** on the job's page, stops a job with status `running` or `paused`, and from 7.14.0 a workflow waiting at one of its approval nodes. After you confirm, AnsibleForms marks the job for abort:

* **A playbook**: the [AnsibleForms runner](../rte/runner/) stops the job's container, the Node runner the playbook's process with its forks, and the job ends `aborted` (`Playbook was aborted by the operator`). A job still waiting for a runner is aborted before it starts.
* **A template job** (AWX, AAP, Ascender, Semaphore, Rundeck, Jenkins): AnsibleForms asks the runner to cancel or stop the job, and the job ends as `aborted`. When the runner refuses, the output shows `Abort request denied`, followed by `reverting abort request`, and the job keeps running. A Jenkins build still in the queue is taken out of it.
* **`workflow`**: the running node jobs are aborted and nothing more starts (see [Running a workflow](../workflows/running.html#abort)).
* **`multistep`**: the step that is running is aborted too, the steps that have not started yet are skipped (`skipping: [Abort is requested]`), and the main job ends as `aborted`.

You can abort your own jobs; an admin, or from 7.3.0 a user whose role sets `manageAllJobs`, can abort any job. `showAllJobLogs` lets a user see other users' jobs, not abort them.

A form with `abortable: false` keeps its jobs from being aborted. From 7.14.0 that holds everywhere and for everybody but an admin: nobody else has an **Abort** button, and the API refuses it with `403`, for a role with `manageAllJobs` too. Up to 7.13 it only hid the button on the form's own page. The form as it is now decides, for a running job too, and the jobs of a form that was removed or renamed are aborted as usual. The [time limit of a paused job](pausing.html#the-pause-time-limit) still applies.

---

## Relaunch a job

**Relaunch** in the row's menu (⋮) of the list, or **Relaunch job** on the job's page, starts a new job from a finished one. It is offered on any job that is not `running`, `paused` or waiting for approval, to users whose role sets the `allowJobRelaunch` role option. On the job's page, **Relaunch job** is a plain button, or a split button with a caret, like the form's **Submit**, when the job offers a second choice: [on its failed hosts](#relaunch-on-the-failed-hosts) or [from its failed node](#relaunch-from-the-failed-node). Its main part is always the full relaunch, and the list's row menu offers the full relaunch only.

The dialog offers:

* **Relaunch**: runs the job again with the values it ran with, as a new job under your name.
* **Verbose mode**: relaunches in verbose mode; shown with the `allowVerboseMode` role option.
* **Edit values before relaunching**, then **Edit & relaunch**: opens the form pre-filled with the job's values, so you can change them before you submit.

From 7.13.0 a job that ran in [check mode](#check-mode) is relaunched as a dry run too, and **Edit & relaunch** opens the form with **check mode** ticked: untick it there to run the form for real.

The build of an execution environment is relaunched from its job's page only, and takes the `allowRteBuild` role option instead.

A relaunch also requires the form to allow it (`allowRelaunch`, true by default) and the job to be **your own**, unless you are an admin or, from 7.3.0, have `manageAllJobs`; `showAllJobLogs`, which relaunched any job up to 7.2, no longer does. From 7.12.0 the button is greyed out when the form does not allow it, or is gone or not available to you, and says so when hovered. How a relaunch is checked against the form's rules, and why a form with a password field may refuse it, is described in [Relaunching](../launch-validation/relaunching.html).

### Relaunch on the failed hosts

From 7.7.0 a job that failed on some of its hosts can run again on those hosts only, leaving the others alone.

The caret of **Relaunch job** then offers **On all hosts**, the full relaunch, and **On failed hosts (N)**, with N the hosts that failed a task or could not be reached. It is offered on an ended job of these kinds:

| Job | Its failed hosts come from | The re-run |
|---|---|---|
| A playbook on an AnsibleForms runner | The recap of its [events](following.html#recorded-events), else the `PLAY RECAP` of its output | A new job, limited to those hosts |
| A job template on AWX, AAP or Ascender | The job's host summaries on that runner | The product's own relaunch on failed hosts, on the runner the job ran on |

A job that ran on one host, or failed on every host, keeps the plain button: a re-run of its failed hosts would be the full relaunch. A failure that `ignore_errors` let pass, or that a `rescue` handled, does not count. Jenkins, Semaphore and Rundeck jobs, workflow and multistep jobs, and the node jobs of a workflow are not re-run on their failed hosts.

The re-run is a new job with the same values as the job it comes from:

* **Hosts**: the failed hosts only, within the job's own limit; a re-run of a re-run stays within the hosts of the one before.
* **Checks**: the same approval, launch validation and permissions as the full relaunch.
* **Dialog**: it lists the hosts before you confirm, without **Edit values before relaunching**.
* **Job page**: **re-run of** links to the job, **re-run from** says **Failed hosts**, and **re-ran hosts** counts them; hover it to read their names.
* **Output**: it starts with a line such as `ok: [Re-run of job 42 on its 2 failed host(s): web07, web19]`.

A failed host whose name Ansible would read as a pattern, with a `*`, a `~` or a `[` for example, is left out of the re-run, and the output says so in a `[WARNING]` line. On an AnsibleForms runner the hosts reach `ansible-playbook` as a limit file, one host per line, so a host name with a comma or a colon stays one host.

### Relaunch from the failed node

From 7.7.0 a failed workflow job can run again from the node that failed, keeping what the nodes before it did.

The caret of **Relaunch job** then offers **From the first node**, the full relaunch, and **From the failed node**. Which workflow jobs offer it:

| Workflow job | From the failed node |
|---|---|
| An AnsibleForms [workflow](../workflows/) | The nodes that succeeded are carried over, and the run starts at the failed node(s) |
| An Ascender workflow job | Ascender's own relaunch of the failed nodes, on the runner the job ran on |
| An AWX or AAP workflow job | Not offered: the full relaunch only |
| A [multistep](../forms/multistep.html) job (deprecated) | Not offered: the full relaunch only |

The new job goes through the same approval, launch validation and permissions as the full relaunch, and its page shows the job it is a **re-run of**, **Failed node** as **re-run from**, and its **pending nodes**. When an AnsibleForms workflow offers it, and what is carried over, is described in [Running a workflow](../workflows/running.html#relaunch-from-the-failed-node).

### Relaunch with pre-filled data

**Edit & relaunch** opens the form with the `prefillJobId` URL parameter, which you can also use in a link of your own:

```text
https://af.example.com/form/new-virtual-machine?prefillJobId=61
```

The form loads the field values stored with job `61` and shows `Form pre-filled with data from previous job #61`. Submitting it starts a new job, checked like any other launch. The pre-fill follows the same rules as a relaunch:

* **Password fields are never stored**, so they are never pre-filled: enter them again. Constants are not stored either.
* The `allowJobRelaunch` role option is required, and the job must be your own (or you are an admin or have `manageAllJobs`).
* A form with `allowRelaunch: false` cannot be relaunched or pre-filled:

```yaml
- name: New Virtual Machine
  type: ansible
  playbook: create-vm.yaml
  allowRelaunch: false
```

A job from before the field values were stored cannot be pre-filled, and the form shows an error instead:

```text
No saved form data found for job <id>. This job may have been created before the relaunch feature was enabled.
```

---

## Approve or reject a job

A job with an [approval point](../forms/approval.html) stops in status `approve` and waits. From 7.3.0 only its launcher, its approvers and the users who may see every job have it in their list.

**Review approval** answers it: click the job's row, use its row menu, or the button on the job's page. It is offered to admins and to the job's approvers: the roles the approval names and, from 7.12.0, its groups, its users and their [delegates](../profile/approvals/delegating.html). The dialog shows the approval's message with the job's values filled in, the form, the job id, who launched it and when, and when they apply, the approvals so far and when it expires.

* **Approve**: the job continues and its status returns to `running`, unless it still needs other approvers or has a next stage.
* **Reject**: the job ends as `rejected`, and its output records `rejected by <username>`. In a [workflow](../workflows/running.html#approvals) only the approval node fails, and the workflow goes on.

From 7.12.0 you can add a comment, and answer from Slack or from a message in Teams, Telegram or your mail: see [Answering an approval](../profile/approvals/answering.html), which also says who may not approve their own job.

A job waiting for approval cannot be relaunched or deleted from the Jobs page; approve or reject it first.

---

## Delete a job

**Delete** in the row's menu (⋮) of the list, or **Delete job** on the job's page, deletes a job with its output after you confirm. Deleting a multistep job deletes its steps too. To delete several jobs at once, tick them in the list's first column and click **Delete (n)** above it. You can delete your own jobs. Admins and, from 7.3.0, users with the `manageAllJobs` role option can delete any job; `showAllJobLogs` no longer can. A role that sets `allowJobDeletion: false` deletes no job at all, not even its own, so the job history stays whole. On the job's page the button is hidden while the job is running or aborting (except for admins and `manageAllJobs`) and while it waits for approval; in the list, the menu entry and the checkbox are greyed out for a job you cannot delete.
