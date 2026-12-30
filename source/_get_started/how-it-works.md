---
layout: default
title: How it works
nav_order: 2
---

# How it works
{: .no_toc }

The parts of an installation, what happens at a launch, and where data is kept
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Architecture

The controller is a Node.js server that serves the web application and a REST API, backed by a MySQL database. It reads forms from YAML files and runs nothing itself: it hands each job to a [runner](runners.html). A playbook goes to an [AnsibleForms runner](rte/runner/), which runs `ansible-playbook` in a container of its own for each job, from an [execution environment](runtime-environments.html)'s image, and a template or job goes to AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins:

<div class="af-diagram" markdown="0">
<svg viewBox="0 0 760 640" role="img" aria-labelledby="afd-title afd-desc" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:100%;height:auto;color:var(--body-text-color);font-family:inherit">
<title id="afd-title">AnsibleForms architecture</title>
<desc id="afd-desc">The browser and an optional MCP client talk to the controller. The controller stores its data in MySQL and in the persistent folder, and connects to data sources, secret stores, git repositories, login providers, notification channels, syslog servers, trace collectors and an optional model provider. It hands each job to a runner: a playbook to one of one or more AnsibleForms runners over a WebSocket each, which run ansible-playbook in a container per job and send the output back, the container from the image of an execution environment, and a template or job to AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins. An optional AnsibleForms builder, handed its builds by the controller, builds the execution environments' images.</desc>
<style>
.afd-box{fill:var(--af-accent-soft);stroke:currentColor;stroke-opacity:.45;stroke-width:1.2}
.afd-main{fill:none;stroke:var(--link-color);stroke-width:1.8}
.afd-solid{fill:var(--body-background-color)}
.afd-back{stroke-opacity:.45}
.afd-inner{fill:var(--body-background-color);stroke:currentColor;stroke-opacity:.35;stroke-width:1}
.afd-opt{stroke-dasharray:5 4}
.afd-t{fill:currentColor;font-size:12px;font-weight:600}
.afd-s{fill:var(--af-muted);font-size:10.5px}
.afd-h{fill:var(--link-color);font-size:14px;font-weight:700}
.afd-line{stroke:currentColor;stroke-opacity:.6;stroke-width:1.3;fill:none}
.afd-go{stroke:var(--link-color);stroke-opacity:.85;stroke-width:1.5;fill:none}
</style>
<defs>
<marker id="afd-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="7" markerHeight="7" orient="auto-start-reverse"><path d="M0,0 L10,5 L0,10 z" fill="currentColor" fill-opacity=".7"/></marker>
</defs>
<rect class="afd-box" x="20" y="70" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="99" text-anchor="middle">Browser</text>
<text class="afd-s" x="105" y="118" text-anchor="middle">forms, designer, jobs, chat</text>
<rect class="afd-box afd-opt" x="20" y="190" width="170" height="70" rx="10"/>
<text class="afd-t" x="105" y="219" text-anchor="middle">MCP client</text>
<text class="afd-s" x="105" y="238" text-anchor="middle">optional</text>
<line class="afd-line" x1="190" y1="105" x2="258" y2="105" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="190" y1="225" x2="258" y2="225" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="260" y="30" width="240" height="300" rx="12"/>
<text class="afd-h" x="380" y="56" text-anchor="middle">Controller</text>
<text class="afd-s" x="380" y="74" text-anchor="middle">Node.js / Express</text>
<rect class="afd-inner" x="280" y="90" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="117" text-anchor="middle">Web app and REST API</text>
<rect class="afd-inner" x="280" y="148" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="175" text-anchor="middle">Form engine, expressions</text>
<rect class="afd-inner" x="280" y="206" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="233" text-anchor="middle">Workflows, schedules</text>
<rect class="afd-inner afd-opt" x="280" y="264" width="200" height="44" rx="8"/>
<text class="afd-t" x="380" y="291" text-anchor="middle">MCP server (optional)</text>
<rect class="afd-box" x="570" y="30" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="45" text-anchor="middle">Data sources</text>
<text class="afd-s" x="655" y="60" text-anchor="middle">databases, REST APIs, files</text>
<rect class="afd-box" x="570" y="73" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="88" text-anchor="middle">Secret stores</text>
<text class="afd-s" x="655" y="103" text-anchor="middle">HashiCorp Vault, CyberArk</text>
<rect class="afd-box" x="570" y="116" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="131" text-anchor="middle">Git repositories</text>
<text class="afd-s" x="655" y="146" text-anchor="middle">forms, playbooks, config</text>
<rect class="afd-box" x="570" y="159" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="174" text-anchor="middle">Login providers</text>
<text class="afd-s" x="655" y="189" text-anchor="middle">LDAP, Entra ID, OIDC</text>
<rect class="afd-box" x="570" y="202" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="217" text-anchor="middle">Notification channels</text>
<text class="afd-s" x="655" y="232" text-anchor="middle">mail, Slack, Teams, webhooks</text>
<rect class="afd-box" x="570" y="245" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="260" text-anchor="middle">Syslog, trace collectors</text>
<text class="afd-s" x="655" y="275" text-anchor="middle">log, audit trail, traces</text>
<rect class="afd-box afd-opt" x="570" y="288" width="170" height="38" rx="10"/>
<text class="afd-t" x="655" y="303" text-anchor="middle">Model provider</text>
<text class="afd-s" x="655" y="318" text-anchor="middle">optional, chat assistant</text>
<line class="afd-line" x1="500" y1="49" x2="568" y2="49" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="92" x2="568" y2="92" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="135" x2="568" y2="135" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="178" x2="568" y2="178" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="221" x2="568" y2="221" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="500" y1="264" x2="568" y2="264" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="500" y1="307" x2="568" y2="307" marker-end="url(#afd-arrow)"/>
<rect class="afd-box" x="20" y="420" width="170" height="60" rx="10"/>
<text class="afd-t" x="105" y="445" text-anchor="middle">Persistent folder</text>
<text class="afd-s" x="105" y="463" text-anchor="middle">forms, playbooks, roles</text>
<rect class="afd-box" x="210" y="420" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="445" text-anchor="middle">MySQL / MariaDB</text>
<text class="afd-s" x="285" y="463" text-anchor="middle">jobs, settings, audit log</text>
<polyline class="afd-line" points="260,310 105,310 105,418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line" x1="285" y1="332" x2="285" y2="418" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<rect class="afd-main" x="380" y="375" width="370" height="150" rx="12"/>
<text class="afd-h" x="565" y="398" text-anchor="middle">Runners</text>
<rect class="afd-inner afd-back afd-opt" x="398" y="416" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-back afd-opt" x="392" y="422" width="158" height="60" rx="8"/>
<rect class="afd-inner afd-opt" x="386" y="428" width="158" height="60" rx="8"/>
<text class="afd-t" x="465" y="453" text-anchor="middle">AnsibleForms runner</text>
<text class="afd-s" x="465" y="471" text-anchor="middle">one or more</text>
<rect class="afd-inner afd-opt" x="568" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="437" text-anchor="middle">AWX</text>
<rect class="afd-inner afd-opt" x="656" y="418" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="437" text-anchor="middle">AAP</text>
<rect class="afd-inner afd-opt" x="568" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="471" text-anchor="middle">Ascender</text>
<rect class="afd-inner afd-opt" x="656" y="452" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="471" text-anchor="middle">Semaphore</text>
<rect class="afd-inner afd-opt" x="568" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="609" y="505" text-anchor="middle">Rundeck</text>
<rect class="afd-inner afd-opt" x="656" y="486" width="82" height="28" rx="7"/>
<text class="afd-t" x="697" y="505" text-anchor="middle">Jenkins</text>
<rect class="afd-inner afd-back afd-opt" x="407" y="553" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-back afd-opt" x="401" y="559" width="150" height="60" rx="10"/>
<rect class="afd-inner afd-opt" x="395" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="470" y="590" text-anchor="middle">Job container</text>
<text class="afd-s" x="470" y="608" text-anchor="middle">from an EE image</text>
<line class="afd-line" x1="470" y1="489" x2="470" y2="551" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="478" y="538">a container per job</text>
<line class="afd-go" x1="440" y1="332" x2="440" y2="373" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<text class="afd-s" x="448" y="351">jobs, output</text>
<text class="afd-s" x="448" y="364">playbooks over a WebSocket</text>
<rect class="afd-box afd-opt" x="210" y="565" width="150" height="60" rx="10"/>
<text class="afd-t" x="285" y="590" text-anchor="middle">AnsibleForms builder</text>
<text class="afd-s" x="285" y="608" text-anchor="middle">optional, builds EE images</text>
<polyline class="afd-line afd-opt" points="370,332 370,530 285,530 285,563" marker-start="url(#afd-arrow)" marker-end="url(#afd-arrow)"/>
<line class="afd-line afd-opt" x1="360" y1="595" x2="393" y2="595" marker-end="url(#afd-arrow)"/>
</svg>
</div>

The components in the diagram each have a role of their own:

| Component | Role |
|---|---|
| **Browser** | The Vue web application: the forms, the [Designer](gui/designer-and-git.html), the job history and the settings |
| **Controller** | Evaluates the forms, records the jobs, runs the workflows and the schedules, hands each job to its runner and follows it, and serves the [REST API](api/) |
| **Runners** | Where jobs run, added under **Connections > Runners**: a form names one with `runner: <name>`, or uses the default runner of its type (see [runners](runners.html)) |
| **AnsibleForms runner** | One or more [AnsibleForms runners](rte/runner/): each runs [ansible forms](forms/ansible.html) in a container per job, from an [execution environment](runtime-environments.html)'s image with its python libraries and collections, and sends the output and the final status back to the controller over one WebSocket, without database credentials (see [How a job runs](run/)) |
| **AnsibleForms builder** | Optional: one or more [builders](rte/builder.html), each building the [execution environments](runtime-environments.html) defined in the Designer and pushing their images to a [registry](registries.html), from which the runners pull them |
| **AWX** | Optional, a runner: an [AWX form](forms/awx.html) launches a job or workflow template on it, and the controller follows its output |
| **AAP** | Optional, a runner: the same as AWX, for Red Hat Ansible Automation Platform |
| **Ascender** | Optional, a runner: the same as AWX, for Ascender |
| **Semaphore** | Optional, a runner: a [Semaphore form](forms/semaphore.html) launches a template on it, and the controller follows its output |
| **Rundeck** | Optional, a runner: a [Rundeck form](forms/rundeck.html) launches a job on it, and the controller follows its output |
| **Jenkins** | Optional, a runner: a [Jenkins form](forms/jenkins.html) builds a job on it, and the controller follows its output |
| **MySQL / MariaDB** | Holds the jobs and their output, the audit log, and the users, credentials and settings the controller runs on; only the controller reads and writes it |
| **Persistent folder** | Holds the files no repository holds, such as the forms, the playbooks and the roles, with the clones of the repositories, the logs and the backups |
| **Data sources** | Fill the fields: [database queries](formfields/enum.html), [REST APIs](expressions/rest-apis.html), files and [other functions](expressions/remote.html) |
| **Secret stores** | Supply the user and password of a credential at use time, see [Secret stores](secret-stores/) |
| **Git repositories** | Keep the forms, the playbooks and the workflows, and since 7.8.0 the users, the credentials, the runners and the settings too, as YAML files under version control (see [Configuration in git](repositories/config-as-code.html)) |
| **Login providers** | Sign the users in: [LDAP, Entra ID and OIDC](authentication/), next to the local users |
| **Notification channels** | Carry the [notifications](notifications/jobs.html) and the approval requests: [mail, Slack, Microsoft Teams, Telegram or a webhook](notification-channels.html) |
| **Syslog servers** | Receive the log and the audit trail as they are written, see [Syslog](production/logs.html#syslog) |
| **Trace collectors** | Optional, from 7.13.0: receive an OpenTelemetry trace of each job, see [Tracing](production/tracing.html) |
| **MCP client, chat** | Optional, both off by default: the [MCP server](mcp/) and the [chat assistant](chat/), which needs a model provider |

By default one container runs the controller, with the web app and the background work, next to one AnsibleForms runner. For several app nodes behind a load balancer and a worker that runs the background work, see [Scaling](production/scaling.html), and for more runners [Several runners](rte/several.html).

### Built with

Each part is built on these components:

| Part | Technology |
|---|---|
| **Controller** | Node.js and Express |
| **Database** | MySQL or MariaDB |
| **Web interface** | Vue 3, with Bootstrap 5 and Font Awesome |
| **AnsibleForms runner** | Go, running each job with Docker, Podman or Kubernetes |
| **AnsibleForms builder** | Go, building the images with BuildKit |

---

## What happens when you launch a form

A launch goes through the same steps whether it comes from the browser or from the [REST API](api/jobs.html):

1. **Load** : the controller reads the forms from their files, sends only the ones the user's [roles](repositories/roles.html) allow, and evaluates server expressions
2. **Submit** : the browser turns the field values into extravars and posts them to `POST /api/v2/job`
3. **Check** : the controller reloads the form for the user's roles and, with [launch validation](launch-validation/) on, checks the values
4. **Record** : the job is stored with status `running`, and what AnsibleForms tells the playbook about the job (its id, the form, the user, the version) is added to the extravars as `__ansibleforms__`
5. **Approve** : a form with an [`approval`](forms/approval.html) point waits until an approver accepts the job
6. **Credentials** : for a playbook, the controller (never the runner) reads the form's credentials from the database or a [secret store](secret-stores/)
7. **Run** : the job goes to its runner, the one the form names with `runner:` or the default of its type. For a playbook, the controller sends the job to its AnsibleForms runner over the runner's WebSocket, with its credentials sealed for it, and the runner runs `ansible-playbook` in a new container (see [How a job runs](run/)), and AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins runs a template or a job. A [workflow](workflows/) runs its nodes, each as a job of its own on its own runner
8. **Follow** : the controller saves the output in the database as it arrives, sent by the runner over its socket for a playbook, or read from the other runners. From 7.12.0, with [`AWX_WEBSOCKET`](customization/features.html#env_AWX_WEBSOCKET) on (it is off by default), AWX, AAP and Ascender push each change over their websocket instead of being polled. The form page re-reads the job every two seconds, and the Jobs page follows it live as the controller announces each change
9. **End** : the job gets its final status, and its [`notifications`](notifications/jobs.html) go out by mail and to its [notification channels](notification-channels.html) when the form asks for them

---

## Where things are stored

Some things are kept only in files, some only in the MySQL database. The users, the connections, the schedules and most settings are in the database, and can be kept in git as well:

| What | In files | In the MySQL database |
|---|---|---|
| Forms, playbooks, workflows, inventories, vars files, roles, categories and constants | Always: in a [git repository](repositories/), or in the persistent folder | No |
| [Execution environments](rte/designer.html) defined in the Designer | Always: in a git repository | No |
| Users, groups, credentials, secret stores, databases, runners, schedules, notification channels, sign-ins and appearance | When a git repository is [used for them](repositories/config-as-code.html), since 7.8.0 | Always: the copy the controller runs on |
| The **General**, **Jobs**, **Security** and **MCP** settings, the SSH key and the known hosts | Always: in `.env` and the SSH folder of the server, and in a git repository used for them | The **Public root URL** only |
| Jobs, output, approvals, stored jobs, API tokens and the audit log | No | Always |

### In git
{: .no_toc }

A repository keeps each kind of object in YAML files, read and written both ways: a pull brings the changes of the files into the database, and a save in the app writes them back to the file, where they wait until **Push** sends it to git. The file then decides what the object is, and the database holds the copy that runs, with what never goes to git. A schedule, for example, has its form and its timing in the file, and its last run and its status in the database only. Without a repository used for them, these objects are in the database alone.

Git never holds a secret: a file names a variable, such as `${LDAP_BIND_PASSWORD}`, and the server keeps its value itself, in the database encrypted (see [Secrets from the environment](secrets-from-the-environment.html)). The [config seed](seed/) is the other way to declare these objects in a file, applied at every start.

### In the database
{: .no_toc }

It is the MySQL database `AnsibleForms`, created at the first start unless `ALLOW_SCHEMA_CREATION` is `0`. The last column says what a git repository can hold too:

| What | Contents | In git too |
|---|---|---|
| **Jobs** | Every [job](jobs/), with its status, extravars and output | No |
| **Approvals** | Who [approved or rejected](forms/approval.html) a job, and the [delegations](profile/approvals/delegating.html) | Yes, the delegations |
| **Stored jobs** | The form values users [stored](jobs/stored-jobs.html) to load again | No |
| **Schedules** | The [schedules](jobs/schedules.html), with their last run and status | Yes, without the last run and status |
| **Users and groups** | The local [users and groups](users-and-groups.html), their passwords hashed, and the LDAP and SSO users as last seen | Yes, without their passwords; of an LDAP or SSO user, only the description and a blocked sign-in |
| **Credentials** | The [credentials](credentials.html), their secrets encrypted with [`ENCRYPTION_SECRET`](customization/security.html#env_ENCRYPTION_SECRET) | Yes, without their secrets |
| **Connections** | The runners, secret stores, databases, registries, repositories, notification channels, syslog servers and trace collectors | Yes, without their secrets |
| **Sign-ins** | The [LDAP and SSO](authentication/) settings | Yes, without their secrets |
| **Appearance** | The [appearance](appearance.html) settings, the labels and the announcements | Yes |
| **Disclaimer** | The versions of the [disclaimer](disclaimer.html), and who accepted them | Yes, the versions |
| **API tokens** | Which [API tokens](profile/api-token.html) users made, not the tokens themselves, and the sessions ended early | No |
| **Audit log** | Who changed what, and when (see [Audit log](observability/audit-log.html)) | No |

### In the persistent folder
{: .no_toc }

It holds what no repository holds, and what the server writes for itself. It is `/app/dist/persistent` in the image and `server/persistent` from source; each path has its own [variable](customization/paths.html):

| Default path | Variable | Contents |
|---|---|---|
| `roles/` | [`ROLES_PATH`](customization/paths.html#env_ROLES_PATH) | The roles no repository holds (see [Roles](repositories/roles.html)) |
| `categories/` | [`CATEGORIES_PATH`](customization/paths.html#env_CATEGORIES_PATH) | The categories no repository holds (see [Categories](repositories/categories.html)) |
| `constants/` | [`CONSTANTS_PATH`](customization/paths.html#env_CONSTANTS_PATH) | The constants no repository holds (see [Constants](repositories/constants.html)) |
| `forms/` | [`FORMS_FOLDER_PATH`](customization/paths.html#env_FORMS_FOLDER_PATH) | The form files, `.yaml` or `.yml`, in subfolders if you like |
| `vars/` | [`VARS_FILES_PATH`](customization/paths.html#env_VARS_FILES_PATH) | The vars files the forms load |
| `workflows/` | [`WORKFLOWS_PATH`](customization/paths.html#env_WORKFLOWS_PATH) | The [workflow](workflows/) files |
| `inventories/` | [`INVENTORY_PATH`](customization/paths.html#env_INVENTORY_PATH) | The inventories |
| `playbooks/` | [`ANSIBLE_PATH`](customization/paths.html#env_ANSIBLE_PATH) | The playbooks of `ansible` forms, and their working directory |
| `repositories/` | [`REPO_PATH`](customization/paths.html#env_REPO_PATH) | The clones of the git repositories, with the files they hold |
| `forms_staging/` | [`FORMS_STAGING_PATH`](customization/paths.html#env_FORMS_STAGING_PATH) | The forms saved in the Designer and not pushed to their repository yet |
| `forms_backups/` | [`FORMS_BACKUP_PATH`](customization/paths.html#env_FORMS_BACKUP_PATH) | The copies the Designer makes before it saves |
| `backups/` | [`BACKUP_PATH`](customization/paths.html#env_BACKUP_PATH) | The database backups |
| `uploads/` | [`UPLOAD_PATH`](customization/paths.html#env_UPLOAD_PATH) | The files uploaded through `file` fields |
| `logs/` | [`LOG_PATH`](customization/logging.html#env_LOG_PATH) | A log and an error log a day, `ansibleforms.<date>.log` and `ansibleforms.errors.<date>.log` |
| `certificates/` | [`HTTPS_CERT`](customization/server.html#env_HTTPS_CERT), [`HTTPS_KEY`](customization/server.html#env_HTTPS_KEY) | The certificate and key, when `HTTPS` is `1` |
| `.env` | | The environment variables saved from the settings pages (unless `ALLOW_ENV_EDIT` is `0`) |

The generated SSH key lives in [`HOME_PATH`](customization/paths.html#env_HOME_PATH), outside the persistent folder by default. To back all of this up, see [Backups](production/backups.html).
