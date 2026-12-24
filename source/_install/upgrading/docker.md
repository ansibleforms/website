---
layout: default
title: Docker
parent: Upgrading
nav_order: 3
---

# Docker
{: .no_toc }

Upgrade a standalone container, without docker-compose
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

A standalone installation is upgraded by replacing its containers: pull the new images, remove the old containers and start new ones with the same `run` commands. Since version 7 there are two, always on the same release: AnsibleForms and the [runner](../rte/runner/docker.html) that runs the playbooks, each job in a container of its own. Your files are stored in the mounted `/app/dist/persistent` folder and your data in MySQL, so both are preserved.

---

## Before you upgrade

Prepare the upgrade so that you can go back if something goes wrong:

* **Take a backup** under **Settings → Backups**. The new release upgrades the database schema at its first start.
* **Read the [changelog](../changelog)** for the releases between your version and the new one.
* **Moving to a new major version?** Follow [Upgrading to v7](../upgrade-7.html) first.
* **Coming from 6.5?** The 7 images run as uid 1000 instead of root: give that user the folders you mount once, for example `sudo chown -R 1000:1000 /srv/apps/ansibleforms/persistent /srv/apps/ansibleforms/ssh`.
* **Coming from 7.2?** The runner gets a file of its own and the app dials it: see [From 7.2 to 7.3](#from-72-to-73) first.
* **Running the Node runner?** An `rte` container of `ansibleforms-rte-full` moves to the AnsibleForms runner in [step 2](#2-replace-the-containers).

---

## From 7.2 to 7.3

Up to 7.2.0 the Node runner read the app's environment file, with the database's settings, and added itself as a runner from `RTE_URL`. That is database mode, deprecated in 7.3.0 and removed in 8.0.0. Since 7.3.0 the app dials the runner and keeps one WebSocket open (`RTE_MODE=inbound`, see [Modes](../rte/modes.html)), and the runner holds no database settings. Once, before step 2:

1. Create `/srv/apps/ansibleforms/rte.env` as the [installation](../installation/docker.html#prepare-the-folders) does, with `RTE_MODE=inbound`, the same `RTE_TOKEN`, `RTE_FILES=local`, `PORT=8000`, `HTTPS=0`, `RTE_IMAGE` and `RTE_JOB_MOUNTS`. No `DB_*`, no `ENCRYPTION_SECRET`, no `RTE_URL`
2. Declare the runner in that mode. Either add the installation's [config seed](../seed/), `persistent/seed.yaml` with the AnsibleForms credential (`url: http://rte:8000`, `password: ${RTE_TOKEN}`) and the runner `rte` (`rte_mode: inbound`), and add `CONFIG_SEED_PATH=/app/dist/persistent/seed.yaml` to the app's environment file. Or, without a seed, add `CONTROLLER_URL` (the app's address) and `RTE_URL=http://rte:8000` to `rte.env` for the runner's first start, and set `RTE_NAME` to the name it has under **Connections → Runners**: the runner signs in with its token, and AnsibleForms moves it to the new mode itself (see [Modes](../rte/modes.html#database-deprecated))

With the seed, the app's environment file holds `RTE_TOKEN` too, the same token, since the seed reads it from there.

---

## 1. Pull the new images

Download the newest images of the tag you run: AnsibleForms, the runner, and the execution environment its jobs run in (`RTE_IMAGE`). The runner pulls that one only when the host does not have it, so pull it again here:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker pull ghcr.io/ansibleforms/ansibleforms:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
docker pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman pull ghcr.io/ansibleforms/ansibleforms:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-runner:7
podman pull ghcr.io/ansibleforms/ansibleforms-rte-full:7
```

</div>
</div>

---

## 2. Replace the containers

Remove the old containers and start new ones with the `run` commands of the [installation](../installation/docker.html). The app reads the database connection from its environment file, with the database user of AnsibleForms (not root). The runner reads its own `rte.env`, without the database's settings, mounts the engine's socket to start the jobs' containers, and the app dials it over a network both containers share:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker stop ansibleforms rte
docker rm ansibleforms rte

docker run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

docker run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /var/run/docker.sock:/var/run/docker.sock --group-add "$(stat -c %g /var/run/docker.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman stop ansibleforms rte
podman rm ansibleforms rte

podman run -d --name ansibleforms --network ansibleforms -p 8000:8000 --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/ansibleforms.env \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  ghcr.io/ansibleforms/ansibleforms:7

podman run -d --name rte --hostname rte --network ansibleforms --restart unless-stopped \
  --env-file /srv/apps/ansibleforms/rte.env -e RTE_ENGINE=podman \
  -v /srv/apps/ansibleforms/persistent:/app/dist/persistent \
  -v /srv/apps/ansibleforms/ssh:/home/node/.ssh \
  -v /run/podman/podman.sock:/run/podman/podman.sock --group-add "$(stat -c %g /run/podman/podman.sock)" \
  ghcr.io/ansibleforms/ansibleforms-rte-runner:7
```

</div>
</div>

An `rte` container started from `ansibleforms-rte-full:7`, as this page once showed, is the [Node runner](../rte/run.html), deprecated and removed in 8.0. To move it to the AnsibleForms runner, add `RTE_IMAGE` and `RTE_JOB_MOUNTS` to `rte.env` as the [installation](../installation/docker.html#prepare-the-folders) shows, and start it with the command above. To keep the Node runner until then, start it from `ansibleforms-rte-full:7` as before, without the socket, with `--stop-timeout 30` so its playbooks can end on a stop.

Coming from 6.5, there is no runner container yet: the `stop` and `rm` commands only find the app. Create the shared network once with `docker network create ansibleforms` (or `podman network create ansibleforms`). As the [installation](../installation/docker.html#prepare-the-folders) does, put the database connection, `ENCRYPTION_SECRET`, a `RTE_TOKEN` of at least 16 characters and `CONFIG_SEED_PATH` in the app's environment file, and create `rte.env` and the config seed. Use your own folders where your 6.5 installation mounted others. The seed adds the runner under **Connections → Runners** as the default runner `rte`; see [Upgrading to v7](../upgrade-7.html#playbooks-run-on-a-runner).

---

## 3. Check the upgrade

Follow the AnsibleForms log while it starts. The first start of a new release upgrades the database schema:

<div class="af-tabs" data-tab-group="engine">
<div class="af-tab-list" role="tablist">
<button type="button" role="tab" class="af-tab" data-tab="docker" aria-selected="true">Docker</button>
<button type="button" role="tab" class="af-tab" data-tab="podman" aria-selected="false">Podman</button>
</div>
<div class="af-tab-panel" role="tabpanel" data-tab="docker" markdown="1">

```bash
docker logs -f ansibleforms
```

</div>
<div class="af-tab-panel" role="tabpanel" data-tab="podman" markdown="1" hidden>

```bash
podman logs -f ansibleforms
```

</div>
</div>

The runner writes its own log, which `docker logs rte` shows. In AnsibleForms, **Help → About** shows the version that is running, and **Observability → Overview → Status** shows the health of the database, the schema and the other systems AnsibleForms depends on.

---

## Roll back

Going back to **7.11.0 or newer** only takes the old tag: run step 2 again with the version you ran before, which **Help → About** showed, in place of `7`, on the AnsibleForms image, the runner's and the jobs' (`RTE_IMAGE`).

An **older release** also needs the backup made before the upgrade (see [Going back to an older release](index.html#going-back-to-an-older-release)):

1. Stop and remove both containers, as step 2 does
2. Empty the database and load the backup, with `<folder>` the backup's folder and the database user of AnsibleForms:

   ```bash
   cd /srv/apps/ansibleforms/persistent
   mysql -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mysql -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

3. Put its configuration and forms back, and remove the folder `roles` 7.11.0 added (below 7.9.0 also `categories` and `constants`):

   ```bash
   sudo cp backups/<folder>/config.yaml config.yaml
   sudo cp -r backups/<folder>/forms/. forms/
   sudo rm -rf roles
   ```

4. Start the containers with the old version's tag

The runner's image has no release before 7.8.0: for an older one, start the [Node runner](../rte/run.html) from `ansibleforms-rte-full` with the same version. 6.5 has no runner and runs as root: start the app alone, with the `ssh` folder mounted at `/root/.ssh`, and take `CONFIG_SEED_PATH` out of its environment file, since 6.5 refuses the seed of 7. Take `ENCRYPTION_SECRET` out too if you added it with 7.
