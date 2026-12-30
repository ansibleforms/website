---
layout: default
title: Role options
parent: Roles
nav_order: 4
---

# Role options
{: .no_toc }

What a role lets its members do, and how the options of several roles combine
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

For admins: every option of a [role](roles.html), what it allows and who has it when no role says otherwise.

---

## The options

The `options` of a role switch features on or off for its members. The role's page shows them in five groups, each option with an (i) that says what it gives, the same text the **Permissions** view of the profile shows:

| Option | Allows the user to | Default |
|---|---|---|
| **Settings** | | |
| `showSettings` | See and change every settings page; the server log and backups have their own options | Admins only |
| `showAppearanceSettings` | Change the appearance settings, without the other settings (from 7.3.0) | Off |
| `showAccessSettings` | Manage the users, groups, delegations and the disclaimer, up to their own rights, without the other settings (from 7.13.0) | Off |
| `showConnectionsSettings` | Manage the connections settings (credentials, runners and more), and SSH, the chat assistant and MCP, without the other settings (from 7.3.0) | Off |
| `allowBackupOps` | Back up and restore the database | Admins only |
| **Observability** | | |
| `showObservability` | See every [Observability page](../observability/) but the two logs, without the settings (from 7.13.0) | Admins only |
| `showLogs` | See the server log | Admins only |
| `showAuditLog` | See the audit log, without the other settings (from 7.3.0) | Admins only |
| **Designer** | | |
| `showDesigner` | See and use the designer | Admins only |
| `allowFormDesign` | Edit the forms, the categories and the constants in the designer. Without it, read-only (from 7.3.0) | On |
| `designAllForms` | Show and edit every form in the designer. Without it, only the forms of the user's roles (from 7.5.0) | On |
| `allowPlaybookDesign` | Edit the playbooks in the designer: save, create, remove and push them. Without it, read-only | On |
| `designAllPlaybooks` | Show and edit every playbook in the designer. Without it, only the ones the user's forms use or no form uses yet (from 7.5.0) | On |
| `allowWorkflowDesign` | Edit the workflows in the designer: save, create, remove and push them. Without it, read-only | On |
| `designAllWorkflows` | Show and edit every workflow in the designer. Without it, only the ones the user's forms use or no form uses yet (from 7.5.0) | On |
| `allowInventoryDesign` | Edit the inventories in the designer: save, create, remove and push them. Without it, read-only | On |
| `allowVarsFileDesign` | Edit the vars files in the designer: save, create, remove and push them. Without it, read-only | On |
| `allowRteDesign` | Edit the [execution environments](../rte/designer.html) in the designer. Without it, read-only (from 7.8.0) | On |
| `allowRteBuild` | Build the execution environments on a [builder](../rte/builder.html) (from 7.8.0) | Admins only |
| `manageBuilders` | Add, change, approve, reject and remove builders (from 7.8.0). Before 7.14.0 the server took these from an admin only | Admins only |
| **Jobs** | | |
| `showJobs` | See the jobs page | On |
| `showAllJobLogs` | See the jobs of every user, not only their own | Admins only |
| `manageAllJobs` | Abort, delete and relaunch the jobs of every user; deleting and relaunching also need the two options below (from 7.3.0). From 7.14.0 the jobs of a form with `abortable: false` are aborted by an admin only | Admins only |
| `showExtravars` | See the extravars of a form and of a job | On |
| `showDebugButtons` | See the debug buttons on a form | On |
| `showArtifacts` | See a job's artifacts: what an AWX job returns, or what a playbook gathered with `set_stats` | On |
| `allowVerboseMode` | Run jobs in verbose mode | On |
| `allowCheckMode` | Run jobs in [check mode](../jobs/actions.html#check-mode), a dry run (from 7.13.0) | On |
| `allowJobRelaunch` | Relaunch a job with the form data of an earlier run | Admins only |
| `allowJobDeletion` | Delete jobs: their own, or every user's with `manageAllJobs`. Without it, the job history stays whole (from 7.3.0) | On |
| `allowScheduledJobs` | Create and manage recurring and one-time schedules, on the **Schedules** page (see the warning below) | Admins only |
| `allowPlannedJobs` | Plan a job to run once at a set time (**Run later**) | On |
| `allowStoredJobs` | Store the data of a form and load it again later | On |
| `allowStoredJobsShare` | Share a [stored job](../jobs/stored-jobs.html) with other users, who load it from the form; it stays theirs (from 7.5.0) | Admins only |
| `allowStoredJobsViewAll` | See and load the stored jobs other users shared (from 7.5.0) | Admins only |
| `allowFileUploads` | Upload files through a form's file fields (from 7.3.0) | On |
| `allowApprovalDelegation` | Hand their approvals to another user for a while, on [Profile > Approvals](../profile/approvals/delegating.html) (from 7.12.0) | On |
| **Access and integrations** | | |
| `admin` | Be an admin, as the members of the `admin` role: every form, the designer, the settings and the users (from 7.6.0) | Off; always on for `admin`, never for `default` |
| `allowLogin` | Sign in to AnsibleForms | On |
| `allowChat` | Use the [chat assistant](../chat/), when it is enabled | On |
| `allowMcp` | Use the [MCP server](../mcp/) from an AI agent, when it is enabled | The role's `allowChat` |
| `allowApiTokens` | Make [API tokens](../profile/api-token.html) for scripts, up to the longest lifetime the instance allows (from 7.3.0) | Admins only |
| `extendedTokenExpiration` | Also make API tokens that never expire; it needs `allowApiTokens` | Off |

---

## Options that include others

Some options include others, and the role's page shows the included ones on and greyed out:

- **`showSettings`** gives `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` and `showAuditLog` too.
- **`manageAllJobs`** gives `showAllJobLogs` too, as acting on every user's jobs means seeing them.
- **The design options** only matter with `showDesigner`, and `extendedTokenExpiration` only with `allowApiTokens`.
- **`allowStoredJobsShare`** and **`allowStoredJobsViewAll`** only matter with `allowStoredJobs`.

Up to 7.2.0, `showAllJobLogs` also let a user abort and delete the jobs it showed; from 7.3.0 that takes `manageAllJobs`. A role from before 7.3.0 with `extendedTokenExpiration` and without `allowApiTokens` gets `allowApiTokens`, so it keeps its tokens.

`designAllForms`, `designAllPlaybooks` and `designAllWorkflows` are always on for admins, and what the designer shows a user without them is described in [Limited designers](../designer/#limited-designers).

`admin` makes a role's users admins whatever the role is called: they get the `admin` role at sign-in, with its defaults. Only an admin turns it on for a role that has members, or adds members to such a role, and a save of the roles that would take admin away from the admin saving them is refused.

---

## How several roles combine

**Admins only** means on for users who hold the `admin` role, and off for everyone else. When a user matches several roles, the options are combined as follows:

- **Between the user's roles**, an option is on only when every role that sets it agrees: an explicit `false` wins. `admin` is the exception: one role that gives it is enough.
- **The `default` role** fills in the options that none of the user's other roles set, so it can hold defaults for everyone.
- **Options set nowhere** take the default from the table.

`showExtraVars`, with a capital V, is accepted as another spelling of `showExtravars`; when either spelling is `false`, the option is off.

---

## Options to grant with care

Two options can do more harm than their names suggest, one by what it gives and one by what it takes away.

{: .warning }
> Treat `allowScheduledJobs` as an admin-level option. Schedules are not owned by the user who created them: every user with the option sees and can change all schedules. A schedule also runs with admin rights, for any form, whatever the creator's own access. Grant it only to roles you would trust as admins.

{: .warning }
> `allowLogin: false` on the `default` role locks out every user whose other roles do not set `allowLogin: true`, including the admins. Grant it back on the roles that must sign in before you save. The app refuses a save that would turn off the sign-in or the settings of the admin saving it, but not of the other admins, and a change made in git is not checked for it.
