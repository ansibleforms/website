---
layout: default
title: Concepts
nav_order: 3
---

# Concepts
{: .no_toc }

The terms used across this documentation, each linked to its page
{: .fs-6 .fw-300 }

---

## Glossary

The terms in alphabetical order:

| Term | Meaning |
|---|---|
| **[AnsibleForms runner](rte/runner/)** | The runner that runs the playbooks and the workflows, of type **AnsibleForms** in the app; it runs each job in a container or pod of its own |
| **[Approval point](forms/approval.html)** | A pause in a job until enough of its approvers approve it, or one of them rejects it |
| **[Builder](rte/builder.html)** | A service that builds the execution environments defined in the Designer and pushes their images to a registry; it runs no jobs |
| **[Category](repositories/categories.html)** | A group in the tree of forms shown on the Forms page, kept under `controller_categories:` |
| **[Config seed](seed/)** | A YAML file (`CONFIG_SEED_PATH`) that declares the admin objects, such as runners and credentials |
| **[Configuration in git](repositories/config-as-code.html)** | Config as code: the settings, the access and the connections kept in a git repository, read and written both ways |
| **[Constant](repositories/constants.html)** | A value every form can name in a placeholder, `$(NAME)`, kept under `controller_constants:` |
| **[Controller](how-it-works.html#architecture)** | The AnsibleForms server: the web interface, the API and the database behind them; it hands each job to a runner and runs no playbook itself |
| **[Credential](credentials.html)** | A stored login, encrypted with `ENCRYPTION_SECRET`: a user and password (and host, port, database), or since 7.3.0 the address and secrets of a service, such as an LDAP directory, an SSO provider, a runner or a HashiCorp Vault |
| **[Designer](designer/)** | The browser editor for categories, constants, forms, playbooks, inventories, vars files, workflows and execution environments, which one person uses at a time |
| **[Execution environment](runtime-environments.html)** | EE for short: the image a job runs in, with python, ansible-core and the collections (`ansibleforms-rte-full` or one of your own) |
| **[Expression](expressions/)** | JavaScript that computes a field value, in the browser (`runLocal: true`) or on the server |
| **[Extravars](formfields/)** | The variables sent to the playbook or template, built from the field values |
| **[Form](forms/)** | A YAML definition that collects input and runs a playbook, a template or a workflow |
| **[Form field](formfields/)** | One input of a form, such as `text`, `enum` or `checkbox`; its value becomes an extravar |
| **[Job](jobs/)** | One run of a form, with its status, extravars and output, kept in the job history |
| **[Join token](runners/list.html#join-tokens)** | A token (`afj_...`) that approves a new runner or builder at once, without waiting for an admin |
| **[Launch validation](launch-validation/)** | The server's own check of a launch, its rules and its extravars, whoever sends it |
| **[Node runner](rte/run.html)** | The first AnsibleForms runner, the server started with `AF_ROLE=rte`, which runs every playbook inside its own container; deprecated, removed in 8.0 |
| **[Notification channel](notification-channels.html)** | A mail server, a Slack or Teams channel, a Telegram chat or a webhook that notifications and approval requests go to |
| **[Persistent folder](customization/paths.html)** | The folder that holds the files AnsibleForms must keep across restarts and upgrades |
| **[Placeholder](expressions/placeholders.html)** | A reference written `$(name)`, replaced by the value of another field, a constant or the current user |
| **[Registry](registries.html)** | The container registry the execution environments' images are pushed to and pulled from |
| **[Repository](repositories/)** | A git remote that AnsibleForms clones and keeps up to date, for the forms, the playbooks or the settings its usage types name |
| **[Role](repositories/roles.html)** | A set of users and groups; a form lists the roles that may see and run it, `default` for everyone |
| **[Role option](repositories/role-options.html)** | A switch of a role that allows its members a feature, such as `showDesigner` or `allowJobRelaunch` |
| **[Runner](runners.html)** | Where a job runs, added under **Connections > Runners**: an AnsibleForms runner for playbooks, or AWX, AAP, Ascender, Semaphore, Rundeck or Jenkins for templates and jobs. A form picks one with `runner:`, or runs on the default runner of its type |
| **[Schedule](jobs/schedules.html)** | A form set to run later, once at a chosen time or again and again |
| **[Secret store](secret-stores/)** | A connection to HashiCorp Vault or CyberArk that supplies a credential's user and password |
| **[Subform](forms/subform.html)** | A reusable set of fields that describes the rows of a `list` field or the object of a `yaml` field |
| **[Worker](production/scaling.html#roles)** | The background work of the controller, such as the schedules, the backups and the repository syncs; a process of its own when there are several controller nodes |
| **[Workflow](workflows/)** | A graph of playbooks, approvals and other workflows linked on success, on failure or always, in AWX's syntax |
{: .terms }
