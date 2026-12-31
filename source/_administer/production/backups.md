---
layout: default
title: Backups
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
---

# Backups
{: .no_toc }

Nightly backups, what they contain, restores, and what else to keep
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## What to back up

The nightly backup covers the database and the local files of the Designer. The rest is yours to copy:

| What | In the nightly backup | What to do |
|---|---|---|
| The database | Yes | Nothing |
| The local forms, roles, categories, constants, workflows, vars files and inventories | Yes | Nothing |
| The environment file of the settings pages, `.env` | Yes, without its master secrets | Keep the secrets, as below |
| `ENCRYPTION_SECRET` and `ACCESS_TOKEN_SECRET` | Never, by design | Keep them in your secret manager: without the encryption secret, the credentials of a backup cannot be read |
| The backups themselves | No: they are on the same volume as the instance | Copy [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) to another host, or [download](#download-and-import) them |
| The local playbooks, the uploads, the certificates and the logs | No | Back up the [persistent folder](../how-it-works.html#in-the-persistent-folder), or keep the playbooks in a repository |
| The SSH key and the known hosts | No | Back up the `.ssh` folder of [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| The clones of the git repositories | No: they can be cloned again | **Push** what waits for it, since a change not pushed is only in the clone |

With the Docker Compose project, a copy of the whole `data/` folder holds all the files, the SSH key, the custom functions and the Ansible roles and collections included.

---

## Nightly backups

AnsibleForms backs itself up every night at midnight, in the timezone of [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (UTC by default). Since 7.8.0 this is the system task **Back up the database**, whose time an admin changes under **Jobs > System** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)); see [System tasks](../jobs/system-tasks.html). These settings control it:

| Variable | Default | Meaning |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Where backups are written, one timestamped folder each |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | How many automatic backups are kept, the nightly ones and the ones before an upgrade, `0` keeps them all; the default was `7` up to 7.5 |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | The command that dumps the database |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | The command that replays a dump on restore |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | How long the dump and the restore may run |

Users with the `allowBackupOps` role option can also take a backup at any time with **Create backup** on the **Backups** page. Only these automatic backups are removed by the retention, and only backups with a usable dump count towards it, so a series of failed nights never pushes out the last good one.

Before an upgrade changes the database, the worker takes a regular backup first, once per release, named *Before the upgrade to &lt;version&gt;*. It shows on the **Backups** page. From 7.15.0 the retention counts and removes it together with the nightly ones; before, it was never removed. If it fails (no dump tool, `BACKUP_PATH` not writable), the upgrade stops and says why, so the app never starts on a half-upgraded database. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` upgrades without a backup.

The commands may be wrappers such as `docker exec <container> mysqldump`, if their first word exists locally. From 7.3.0 they run without a shell: quotes and `$NAME` from the command's environment work, but `;`, `|`, `&&`, `>` and `<` are refused.

---

## Database rights

The dump runs as [`DB_USER`](../customization/server.html#env_DB_USER), and needs no more than the rights the application itself needs:

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

The dump is taken with `--no-tablespaces`, so the server-wide `PROCESS` right is not needed, and it skips the tables that describe the running processes (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). The restore replays it as the same user. The **Status** page shows a warning on its **Database user** check when the user has rights on every database, as `root` has.

---

## What a backup contains

Each backup is a folder under `BACKUP_PATH`, named after its UTC timestamp (`YYYYMMDDHHmmss`), holding:

| File | Content |
|------|---------|
| `ansibleforms.sql` | The dump of the `AnsibleForms` database: users, groups, credentials, jobs, settings, the audit trail |
| `config.yaml` | The file at [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), deprecated since 7.11.0, while it is there |
| `forms/` | The folder at [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | The folders at [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) and [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), from 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | The folders at [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) and [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), from 7.11.0 |
| `staging/` | The folder at [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), from 7.11.0 |
| `managed.env` | The environment file the settings pages write, without `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` and `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | The description of the backup |

Each folder comes with its symbolic links, listed in `<folder>-links.json`; a folder that is not set or not there is left out. The backup page shows one field per folder it holds.

The playbooks at [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) are **not** in a backup: they are the runner's, and can be large. Keep them in a repository, or back up that folder or the persistent volume yourself.

A backup whose dump fails is removed again and logged as an error. The **Status** page warns when there is no backup or the newest one is more than two days old, shows a problem when the newest one has no usable dump, and checks that the dump tool exists.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) instead keeps the designer's restore points (60 days by default).

---

## Download and import

A backup leaves the host, and comes back or goes to another host, as one `.tar.gz` file from the **Backups** page:

| Action | What it does |
|---|---|
| **Download** | In a backup's row menu and on its page, from 7.4.0. Saves the backup folder as `ansibleforms-backup-<folder>.tar.gz`. |
| **Import backup** | Above the list, from 7.11.0. Takes a downloaded file and an optional description, which replaces the archive's own, and adds it to the list as a new backup. Nothing is restored yet. |

An import takes at most 10 GiB, and 20 GiB unpacked. An archive that is not a backup made by AnsibleForms, or that has no database dump, is refused. Both actions are written to the [audit trail](../observability/audit-log.html). A downloaded file holds the whole database and the environment file with its other credentials, such as `DB_PASSWORD`, so keep it as safe as the instance itself.

---

## Restoring a backup

Restore from the [**Backups** page](../gui/administration.html#restore), with **Create a new backup before restoring** ticked. A restore:

* replays `ansibleforms.sql`, which replaces the whole database; from 7.3.0 a backup of an older release is then upgraded again, as at the start of a new release, and a patch that fails is reported. From 7.14.0 the tables the backup does not hold, added by a newer release, are dropped before that upgrade: otherwise the token of an AWX connection and the login of the mail server could be lost
* copies `config.yaml` back when the backup has one, and replaces each folder it holds with the backup's copy: files that are not in the backup are removed instead of kept, the folder's links and mode stay, and a failed copy rolls the folder back. A folder the backup does not hold, as in a backup of before 7.11.0 holding the forms only, is left as it is
* does **not** restore `managed.env`, because it describes the host the backup came from. The **Restore environment** button puts it back on request, keeps the current file as `.env.bak`, and needs a restart.

To go back to an older release, restore the backup with **that** release running, or by hand, never with the newer one, which upgrades the database again at once: see [Going back to an older release](../upgrading/index.html#going-back-to-an-older-release).

A backup without a usable dump is refused; from 7.14.0 one whose dump is cut short is too, before anything is touched. A restore that fails halfway leaves the database partly restored: fix the cause and run the restore again, before AnsibleForms restarts.

Jobs that were running when the backup was taken come back as `abandoned`, since nothing follows them any more.

On a new host, set the same `ENCRYPTION_SECRET` before you restore, or the stored credentials cannot be decrypted. With another key, see [Restoring it](../security/secrets/backups-and-loss.html#restoring-it).
