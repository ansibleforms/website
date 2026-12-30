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
* **Keep a copy of `docker-compose.yml`, `.env` and `data/seed.yaml`**, outside the project's folder: a [rollback](#roll-back) needs them.
* **Read the [changelog](../changelog)** for the releases between your version and the new one.
* **Moving to a new major version?** Follow [Upgrading to v7](../upgrade-7.html) first.
* **Coming from 6.5?** The project gets a runner, new settings and another user for its files: see [From 6.5 to 7](#from-65-to-7) first.
* **Coming from 7.6 or older, 6.5 included?** The project's MySQL moves from 8.4 to 9.7: see [From 7.6 to 7.7](#from-76-to-77) before you take the new `docker-compose.yml`.
* **Coming from 7.2?** Update `docker-compose.yml` and `data/seed.yaml` together: see [From 7.2 to 7.3](#from-72-to-73) first.
* **Coming from 7.8 or older?** The runner runs each job in a container of its own: see [From 7.8 to 7.9](#from-78-to-79).
* **Coming from 7.9, 7.10 or 7.11?** Take the new `docker-compose.yml`: from 7.12.0 the jobs may write `data/ansible/roles` and `data/ansible/collections`, which the sample playbook that installs from Galaxy needs.

---

## From 6.5 to 7

The 6.x project, on its `release/6.x` branch, has no runner, runs as root and connects to MySQL as root. Do these steps once, in the project's folder, before you start 7:

1. Do steps 1 to 3 of [From 7.6 to 7.7](#from-76-to-77), while MySQL still runs 8.4
2. Take `docker-compose.yml` and `data/seed.yaml` from the repository's `main` branch, and keep your `.env` and your `data` folder. The seed declares the runner; without it the app refuses to start
3. In `.env`, change `HOME_DIR=/root` to `HOME_DIR=/home/node`. The containers mount `data/ssh` and `data/git` there; with the old value AnsibleForms makes a new SSH key, and your servers and repositories refuse it
4. Add the settings 7 needs to `.env`: the MySQL root password (the one `MYSQLDB_PASSWORD` holds when `MYSQLDB_USER` is `root`), a token of at least 16 characters, and the runner's engine:

   ```bash
   MYSQLDB_ROOT_PASSWORD=<the password of root>
   RTE_TOKEN=<at least 16 characters>
   RTE_ENGINE=docker
   ENGINE_SOCKET=/var/run/docker.sock
   ENGINE_SOCKET_GID=<the output of: stat -c %g /var/run/docker.sock>
   RTE_USER=1000
   ```

5. The 7 images run as uid 1000 instead of root. Make the folders 7 adds, then give that user all of `data` except the MySQL files:

   ```bash
   sudo mkdir -p data/python data/vars data/uploads
   sudo find data -path data/mysql -prune -o -exec chown 1000:1000 {} +
   ```

Then pull and start as below. The first start moves the AWX connections to **Connections → Runners**, the mail settings to a mail channel, and the roles, categories and constants of `config.yaml` to folders of their own. An admin who still has the default password chooses a new one at the next sign-in.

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
* Set `ENGINE_SOCKET_GID` to the group of the engine's socket on your host, not the `0` of the repository. With the wrong group every job fails with `permission denied` on `/run/engine.sock`. A runner of 7.14.0 or later then shows as unhealthy, and its log names the group to set; an older one looks healthy:

  ```bash
  sudo sed -i "s/^ENGINE_SOCKET_GID=.*/ENGINE_SOCKET_GID=$(stat -c %g /var/run/docker.sock)/" .env
  ```

* Make the folders the jobs mount before the first job runs. Docker makes a missing one as root, and then uploads, variable files and `pip install` fail with `permission denied`:

  ```bash
  sudo install -d -o 1000 -g 1000 data/python data/vars data/uploads
  ```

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

MySQL upgrades its files when its version changes, which can take minutes on a slow disk. When the command ends with `container af_db is unhealthy` meanwhile, follow `sudo docker compose logs -f mysqldb` until it is `ready for connections`, then run it again.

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

In AnsibleForms, **Help → About** shows the version that is running, and **Observability → Overview → Status** shows the health of the database, the schema and the other systems AnsibleForms depends on.

---

## Roll back

Going back to **7.11.0 or newer** only takes the old tags: pin the version you ran before, which **Help → About** showed, on the AnsibleForms image, the runner's image and `RTE_IMAGE` in `docker-compose.yml`, in place of `7`, and run step 2 again. Set the tags back to `7` to receive updates again.

An **older release** also needs its files and the backup back (see [Going back to an older release](index.html#going-back-to-an-older-release)):

1. Find the backup made before the upgrade. The one AnsibleForms made itself is described as *Before the upgrade to* and the new version:

   ```bash
   cd /srv/apps/ansibleforms-docker
   grep -H description data/backups/*/meta.yaml
   ```

2. Stop the app and the runner, and leave MySQL running:

   ```bash
   sudo docker compose stop app rte
   ```

3. Empty the database and load the backup, with `<folder>` the backup's folder:

   ```bash
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms"'
   sudo docker compose exec -T mysqldb sh -c 'mysql -uroot -p"$MYSQL_ROOT_PASSWORD" AnsibleForms' < data/backups/<folder>/ansibleforms.sql
   ```

4. Put its configuration and forms back, and remove the folder `roles` 7.11.0 added (below 7.9.0 also `categories` and `constants`):

   ```bash
   sudo cp data/backups/<folder>/config.yaml data/config.yaml
   sudo cp -r data/backups/<folder>/forms/. data/forms/
   sudo rm -rf data/roles
   ```

5. Put back the `docker-compose.yml`, `.env` and `data/seed.yaml` you kept (the repository also tags them as `v<version>`, from 7.3.0), and pin the old version in place of the major tag. When the upgrade moved MySQL to 9.7, change the old file's MySQL image to `mysql:9.7`: 8.4 does not start on the upgraded files
6. Start the project. `--remove-orphans` removes the runner's container when the old file has none, as in 6.5:

   ```bash
   sudo docker compose up -d --remove-orphans
   ```

From 7.8.0 to 7.10.x you can keep what was saved after the upgrade: skip step 3. The roles, categories and constants are then those of the backup. The runner's image has no release before 7.8.0: an older `docker-compose.yml` runs its `rte` service from `ansibleforms-rte-full`.

**VIDEO**: [How to upgrade AnsibleForms](https://www.youtube.com/watch?v=5ZDJ8CcUx5c)
