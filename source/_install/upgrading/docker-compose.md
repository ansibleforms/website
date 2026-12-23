---
layout: default
title: Docker Compose
parent: Upgrading
nav_order: 2
---

# Docker Compose
{: .no_toc }

Upgrade an installation made with the docker-compose project
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

The docker-compose project runs three containers: MySQL (`mysqldb`), AnsibleForms (`app`) and the [runner](../rte/runner/) that runs the playbooks (`rte`), which starts each job in a container of its own. AnsibleForms, the runner and the jobs' image (`RTE_IMAGE`) use the image tag `7`, which always points to the newest 7.x release. An upgrade pulls the images again and recreates the containers whose image changed. Everything that must persist is stored in the `data` folder and is preserved.

---

## Before you upgrade

Prepare the upgrade so that you can go back if something goes wrong:

* **Take a backup** under **Settings → Backups**. The new release upgrades the database schema at its first start.
* **Read the [changelog](../changelog)** for the releases between your version and the new one.
* **Moving to a new major version?** Follow [Upgrading to v7](../upgrade-7.html) first.
* **Coming from 6.5?** The 6.x project, on its `release/6.x` branch, has no `rte` container. Update your copy of the project to its `main` branch, keeping your `.env` settings and your `data` folder, so that `docker-compose.yml` has the `rte` service. That compose file sets `CONFIG_SEED_PATH`, and a 6.x `data` folder has no `seed.yaml`: copy `data/seed.yaml` from the repository, and add `RTE_TOKEN` (at least 16 characters) to your `.env`, as the repository's `.env` has it. Without them the app refuses to start. The 7 images run as uid 1000 instead of root: give that user the `data` folder once, leaving the MySQL files to MySQL, with `sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +`. The `data/ssh` folder is now mounted at `/home/node/.ssh` instead of `/root/.ssh`.
* **Coming from 7.6 or older, 6.5 included?** The project's MySQL moves from 8.4 to 9.7: see [From 7.6 to 7.7](#from-76-to-77) before you take the new `docker-compose.yml`.
* **Coming from 7.2?** Update `docker-compose.yml` and `data/seed.yaml` together: see [From 7.2 to 7.3](#from-72-to-73) first.
* **Coming from 7.8?** The runner runs each job in a container of its own: see [From 7.8 to 7.9](#from-78-to-79).
* **Coming from 7.9, 7.10 or 7.11?** Take the new `docker-compose.yml`: from 7.12.0 the jobs may write `data/ansible/roles` and `data/ansible/collections`, which the sample playbook that installs from Galaxy needs.

---

## From 7.2 to 7.3

Up to 7.2.0 the `rte` service, then the Node runner, got the database's settings and its runner, declared in `data/seed.yaml`, ran in database mode, deprecated in 7.3.0 and removed in 8.0.0. Since 7.3.0 the app dials the runner on `http://rte:8000` and keeps one WebSocket open (`RTE_MODE=inbound`, see [Modes](../rte/modes.html)), and the runner holds no database settings. Take both files from the repository's `main` branch, keeping your `.env`:

| File | What changes |
|---|---|
| `docker-compose.yml` | The `rte` service no longer reads `.env`: it gets `RTE_MODE=inbound`, `RTE_TOKEN` and `RTE_FILES=local`, and no `DB_*` |
| `data/seed.yaml` | An AnsibleForms credential `rte`, with `url: http://rte:8000` and `password: ${RTE_TOKEN}`, and the runner `rte` with `rte_mode: inbound` and `credential: rte` |

Change both. With only the new compose file, the seed keeps the runner `rte` in database mode: the app calls the runner as a 7.2 one, which the new runner does not answer, and no playbook runs. A seed you changed yourself needs the same credential and `rte_mode`.

A runner the seed created stays managed, read-only under **Connections → Runners**, even after you remove `CONFIG_SEED_PATH`: only a seed that is applied releases a runner it no longer declares. So keep the seed and set `rte_mode` there, rather than removing `CONFIG_SEED_PATH` to change the runner by hand.

The [installer](../installation/installer.html#upgrade) does this on its own: its upgrade replaces `docker-compose.yml`, and `data/seed.yaml` when it is one the repository shipped, unchanged. One changed by hand is kept, and the new one is saved beside it.

---

## From 7.6 to 7.7

From 7.7.0 the project's `docker-compose.yml` runs MySQL 9.7, the LTS release after 8.4. MySQL upgrades its files in place at its first start, once you have done these steps while it still runs 8.4:

1. Back up the database, as before any upgrade
2. List the users that still sign in with `mysql_native_password`, which MySQL 9 no longer has, and move each of them to `caching_sha2_password` with its own password:

   ```bash
   sudo docker compose exec mysqldb mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   sudo docker compose exec mysqldb mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Remove the line `mysql_native_password=ON` from `data/mysql/my.cnf`: MySQL 9 refuses to start with it
4. Take the new `docker-compose.yml`, then pull and start as below

The [installer](../installation/installer.html#upgrade) does these steps on its own, for root and the app's user.

---

## From 7.8 to 7.9

From 7.9.0 the `rte` service is the [AnsibleForms runner](../rte/runner/), in place of the Node runner: it starts each job in a container of its own, from `RTE_IMAGE`, through the engine's socket. Take `docker-compose.yml` from the repository's `main` branch, keeping your `.env`:

* Add `RTE_ENGINE`, `ENGINE_SOCKET`, `ENGINE_SOCKET_GID` and `RTE_USER` to your `.env`, as the repository's `.env` has them
* A job sees its playbooks and these of `data`: `ansible`, `ssh`, `git/.gitconfig`, `python`, `vars` and `uploads`
* Other files of `data` a playbook reads go in its repository or in [`RTE_JOB_MOUNTS`](../rte/runner/docker.html#host-folders-in-the-jobs)

The [installer](../installation/installer.html#upgrade) writes the new compose file and adds those settings to `.env` on its own. Jobs read `vars` and `uploads` but cannot change them, and a file of `data` your playbooks read outside those folders still needs its repository or `RTE_JOB_MOUNTS`.

---

## 1. Pull the new images

Download the newest images of the tags in `docker-compose.yml`:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
cd /srv/apps/ansibleforms-docker
sudo docker compose pull
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
cd /srv/apps/ansibleforms-docker
sudo podman-compose pull
```

</div>
</div>

---

## 2. Recreate the containers

Start the project again; the containers whose image changed are recreated:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose up -d
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose down
sudo podman-compose up -d
```

</div>
</div>

---

## 3. Check the upgrade

Follow the AnsibleForms log while it starts. The first start of a new release upgrades the database schema, and the app dials the runner once it is up:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
sudo docker compose logs -f app
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
sudo podman-compose logs -f app
```

</div>
</div>

In AnsibleForms, **Help → About** shows the version that is running, and **Settings → Status** shows the health of the database, the schema and the other systems AnsibleForms depends on.

---

## Roll back

To go back to the release you ran before, the version **Help → About** showed before the upgrade, pin its exact tag in `docker-compose.yml` on the AnsibleForms image, the runner's image and `RTE_IMAGE`, in place of `7`, and run step 2 again. If that release does not start on the upgraded database, restore the backup you took under **Settings → Backups**. Set the tags back to `7` to receive updates again.

**VIDEO**: [How to upgrade AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
