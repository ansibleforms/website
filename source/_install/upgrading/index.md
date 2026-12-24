---
layout: default
title: Upgrading
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
---

# Upgrading
{: .no_toc }

Move AnsibleForms to a newer release
{: .fs-6 .fw-300 }

---

For administrators of a running instance: move to a newer release, with the method you installed it with.

---

## In this section

The upgrade procedure depends on how you installed AnsibleForms. Each method is described on its own page:

| Page | What it covers |
|---|---|
| [Upgrading to v7](../upgrade-7.html) | What to change while still on 6.5, before you move to 7 |
| [With the installer](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, for an installation the installer made or can take over: backup, release notes and rollback |
| [Docker](docker.html) | Pull the new image and recreate the container with the same settings |
| [Docker Compose](docker-compose.html) | Pull the new image and restart the docker-compose project |
| [From source](from-source.html) | Pull the new code, rebuild it and restart the application |
| [Kubernetes](kubernetes.html) | Refresh the chart repository and run `helm upgrade` with your values |

{: .note }
> **Backup first** Take a backup before you upgrade (**Settings → Backups**). The database schema is upgraded at the first start of the new release, so the backup is your rollback point if something goes wrong. From 7.3.0 the worker also takes one itself before it upgrades from an older release, named after the release, unless [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) is `0`.

The release you receive depends on the image tag you run: `latest` follows the newest major version, while a tag such as `7` stays on that major version. All tags are listed under [Image tags](../installation/#image-tags).

---

## Going back to an older release

An older release starts on a database a newer one upgraded, and can look healthy, but it no longer finds everything the upgrade moved. What you restore depends on the release you go back to:

| Back to | What to restore | Why |
|---|---|---|
| 7.11.0 or newer | Nothing | These releases read the same database and files |
| 7.8.0 to 7.10.x | `config.yaml` of the backup, or the whole backup | The roles left `config.yaml` for a folder of their own in 7.11.0, the categories and constants in 7.9.0. Without them there are no forms, and no job runs |
| 7.7.x or older | The whole backup | 7.8.0 also changed how a one-time schedule keeps its moment, and 7.6.0 renamed a column of the settings |
| 6.5 | The whole backup | The AWX connections, the mail settings and the datasource definitions moved or are gone, and 6.5 shows its schema page instead of the forms |

Use a backup made **before** the upgrade: your own, or the one AnsibleForms makes itself before it upgrades the database, from 7.3.0, described as *Before the upgrade to* and the new version. One made on the new release holds an empty `config.yaml`. Whatever was saved after the backup, jobs included, is lost with a whole restore.

Three things hold for every method:

* **Empty the database first**, then load the backup: the tables only the newer release has would otherwise stay, and confuse the next upgrade
* **Remove the folder `roles`** once `config.yaml` is back, when you go below 7.11.0, and `categories` and `constants` too below 7.9.0, never in 7.9 or 7.10, which use them: the older release ignores what you remove, but the next upgrade would use them instead of your `config.yaml`
* **Keep MySQL on 9.7** if the upgrade moved it there: MySQL 8.4 refuses to start on the files of 9.7, while the older releases of AnsibleForms run on 9.7

The steps of each method are under **Roll back** on its page: [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [From source](from-source.html#roll-back) and [Kubernetes](kubernetes.html#roll-back). The [installer](../installation/installer.html#load-a-backup-by-hand) offers its own rollback right after an upgrade, which restores the database.
