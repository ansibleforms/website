---
layout: default
title: "A runner's settings"
parent: Connecting a runner
nav_order: 3
---

# A runner's settings
{: .no_toc }

Its tabs, the settings of an AnsibleForms runner, and Test connection
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Tabs

A runner's page shows its fields in tabs, plus what runs on it:

| Tab | What it holds |
|---|---|
| Details | The name, the description, the **Type** and the **Version**, then the **Default** and **Enabled** switches. For an AnsibleForms runner also its **Mode**, the `RTE_MODE` it runs with (see [Modes](../rte/modes.html)), and in a socket mode its **Connection** |
| Settings | An AnsibleForms runner's only: its **Default image**, its **Image** and its settings (see [The Settings tab](#the-settings-tab)) |
| Credentials | The **Credential** it signs in with, a credential of Connections > Credentials of the runner's type, which holds its token or login and its server's address. An AnsibleForms runner's holds its `RTE_TOKEN`, and its address unless it is outbound. **Project** for Semaphore, Rundeck and Jenkins |
| Forms | The forms that run on it, and how: **Names it** or **As the default runner**. A row opens the form |
| Jobs | The latest 100 jobs that ran on it, with their status, start, end and duration. A row opens the job |

Each tab has its own address, such as `/settings/runners/<id>/rte` for Settings, so a link or a bookmark opens it. A runner without that tab opens on Details.

**Name** is the name the runner signs in with, its `RTE_NAME`. After a rename here, set `RTE_NAME` to the new name where the runner runs and restart it, or a runner with a `CONTROLLER_URL` asks to join as a new one under the old name. Change the `runner:` of the forms that name it too. From 7.14.0 the jobs it ran follow the new name; up to 7.13 they keep the old one.

**Type** and **Mode** are read only: a runner keeps its type, and its mode is the one it joined with. **Version** is an AnsibleForms runner's release, a dash until it connects; for another product, the version its last connection test read.

**Connection** is a badge, **Connected** or **Not connected**. On hover, **Connected** shows the controller node that holds its socket, the runner's release, and how many of its jobs run. **Not connected** means no controller node holds a socket to it: check that the runner runs, its address or `CONTROLLER_URL`, and its token.

The two switches of the Details tab are fields as the others, written by **Save**. **Default** makes the runner the default of its type; it is turned off by making another runner the default. **Enabled** turns the runner on or off: turned off, no job goes to it, its type's default included (see [Default and Enabled](list.html#default-and-enabled)).

A runner that asked to join opens with a yellow box, **This runner asked to join**, with its fingerprint and what it said of itself, and **Approve** and **Reject** (see [Approving a runner](list.html#approving-a-runner)). A runner of the [config seed](../seed/) says so at the top of its page, and is read only. Without the **admin** role every runner's page is read only.

---

## The Settings tab

The Settings tab manages an AnsibleForms runner from the controller, without editing its environment where it runs.

**Settings.** A runner in outbound or inbound mode has four settings, each empty by default:

| Setting | The same as | What it does |
|---|---|---|
| Max concurrent jobs | [`RTE_MAX_JOBS`](../customization/server.html#env_RTE_MAX_JOBS) | How many playbooks it runs at once, `10` by default and `10000` at most; `0` sets no limit |
| Job files cache | [`RTE_CACHE_MB`](../customization/server.html#env_RTE_CACHE_MB) | How much of the job files the controller sent it keeps, in MB, `1024` by default and `1048576` at most; `0` keeps none |
| Drain time on stop | [`RTE_DRAIN_SECONDS`](../customization/server.html#env_RTE_DRAIN_SECONDS) | How long a stopping [Node runner](../rte/run.html) waits for its running playbooks, `25` seconds by default and `86400` at most. The AnsibleForms runner does not use it: its jobs' containers go on while it restarts |
| Job files | [`RTE_FILES`](../customization/server.html#env_RTE_FILES) | **Transfer**: the controller sends a job's files with the job. **Local**: it runs from its own mounted folders |

**Which value wins.** A value on the page wins over the same variable set on the runner. A field left empty uses the runner's own variable, else the default. Under each field the page says which: **Overrides RTE_MAX_JOBS set on the runner (3)**, or **Empty: the runner uses its own RTE_MAX_JOBS, 3**; the placeholder shows the value an empty field stands for.

**How they reach the runner.** The settings are stored with the runner in the controller's database. The controller sends them over the runner's socket when it connects and whenever they are saved, and the runner applies them at once: a smaller cache is trimmed, a new limit counts from the next job. The runner keeps them in memory only and writes no file: after a restart it gets them again as it connects, before its first job.

A Node runner in database mode (deprecated) has no socket: it reads these settings from its own variables, and the tab says so.

**Default image.** From 7.9.0 a [runner](../rte/runner/) that is connected, which runs each job in a container of its own, has a **Default image** on this tab: the image its jobs run in when their form names none. It offers `rte-full`, `rte-core` and the Designer's execution environments with a successful build. Left at **Its own image (RTE_IMAGE)**, the jobs run in the runner's `RTE_IMAGE`. A form names its own with `executionEnvironment` (see [Its execution environment](../forms/ansible.html#its-execution-environment)). A Node runner runs every job in its own image, so its tab has no such field.

**Image.** The image chosen when the runner was added in the interface, to start its container from, with a button to copy it. It is a note: changing what the runner runs is done where it runs.

---

## Test connection

The buttons top right act on the runner as it is saved. Next to **Save** are **Test connection** and **Delete**, and on the Credentials tab **Add credential**, which makes a credential of the runner's type and chooses it. A token or password is never shown again once saved: change it on the credential.

**Test connection** checks that the runner answers and accepts its token or login, and says so in a message: **Runner connection is OK**, or why it failed. For an AnsibleForms runner the message adds its release and the controller node that holds its socket, and for a Node runner its ansible-core version. It runs no job. For an AnsibleForms runner it also checks the contract the runner speaks (see [The contract](../rte/images.html#the-contract)):

| Mode | What the test reads | When it fails |
|---|---|---|
| Outbound or Inbound | Who holds its socket, as every controller node records it, and what the runner said when it connected. It calls nothing | No controller node holds a socket to it: *the runner '&lt;name&gt;' (outbound) is not connected: it has not dialed the controller: check its CONTROLLER_URL, its token and the network from the runner to the controller*, or for an inbound one, *no controller node could dial it at &lt;address&gt;: check its RTE_URL, its token and the network from the controller to the runner*. Or the runner speaks another contract than 3 |
| Database (deprecated) | The runner's `/rte/v1/health`, called with its token | The runner does not answer at its address, refuses the token, or speaks another contract than 2 |

From 7.14.0 the test also fails for a runner that is connected but cannot use its engine (Docker, Podman or Kubernetes), for example with a wrong `ENGINE_SOCKET_GID`, and gives the reason: *the runner '&lt;name&gt;' is connected but cannot use its engine, so no job can run: permission denied*. The **Status** page then says **cannot run jobs** for it. The runner itself must be of 7.14.0 or later: an older one does not tell, and its test says OK.

The **Connection** badge of the Details tab shows the socket state without a test: a runner that cannot use its engine is **Connected** there.
