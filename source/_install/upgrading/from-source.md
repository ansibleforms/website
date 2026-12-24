---
layout: default
title: From source
parent: Upgrading
nav_order: 5
---

# From source
{: .no_toc }

Upgrade an installation built from source
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

An installation built from source is upgraded by checking out the new release, rebuilding it and restarting the application. Your settings, forms, playbooks, certificates and logs are stored in `server/persistent`, which Git and the build do not modify.

---

## Before you upgrade

Prepare the upgrade so that you can go back if something goes wrong:

* **Take a backup** under **Settings → Backups**. The new release upgrades the database schema at its first start.
* **Read the [changelog](../changelog)** for the releases between your version and the new one.
* **Moving to a new major version?** Follow [Upgrading to v7](../upgrade-7.html) first.
* **Check the Node.js version** the new release is built with: `git show <version>:.nvmrc` prints it, after the `git fetch` of step 1.
* **Install the MariaDB client** (`mariadb-client`, or `mariadb` on RHEL) if it is missing: the backups need it, and AnsibleForms does not upgrade the database before it has made one.
* **Coming from 6.5?** The playbooks run on a runner of their own: see [From 6.5 to 7](#from-65-to-7) as well.

---

## From 6.5 to 7

6.5 ran the playbooks inside the app; 7 runs them on a runner, a second process. Once, on top of the steps below:

1. Before you stop 6.5, install the MariaDB client and `sshpass`, take the backup, and keep a copy of the whole `persistent` folder. The backup leaves out the playbooks, the certificates and `persistent/.env`:

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Move to the Node.js version of the new release, stop the app with `pm2 stop ansibleforms`, and do steps 1 and 2 below
3. Before the first start, add `RTE_TOKEN` and `CONFIG_SEED_PATH` to `persistent/.env`, and make the config seed `persistent/seed.yaml`, both as the [installation](../installation/from-source.html#run) shows
4. In place of step 3 below, start the app, then the runner for the first time:

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

An admin who still has the default password chooses a new one at the next sign-in. `ADMIN_PASSWORD` does not change an admin that exists.

---

## 1. Get the new release

Fetch the release tags and check out the release you want. Release tags carry the version number, and `git tag` lists them; the `main` branch can hold changes that are not released yet:

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Rebuild

Rebuild in the same three steps as at installation. First rebuild the client:

```bash
cd client
npm ci
npm run build
```

Then update the server's dependencies:

```bash
cd ../server
npm ci --omit=dev
```

Finally copy the rebuilt client into the server's `views` folder again:

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Compare `.env.example`, at the repository root, with your `persistent/.env` to pick up any settings that the release adds.

---

## 3. Restart

Restart the application and its runner, the [Node runner](../rte/run.html) (the same server with `AF_ROLE=rte`), to load the new code. The database schema is upgraded at the first start:

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Coming from 7.2, the runner ran in database mode, with the database settings and `RTE_URL`, deprecated in 7.3.0 and removed in 8.0.0. Start it again in inbound mode, and declare it with an AnsibleForms credential in the seed or under **Connections → Runners**, as the [installation](../installation/from-source.html#run) shows: `pm2 delete ansibleforms-rte`, then its `pm2 start` command.

If you run the application without PM2, stop `npm run start` and the runner's process, and start them again.

---

## 4. Check the upgrade

Follow the application log while it starts:

```bash
pm2 logs ansibleforms
```

The version alone does not say that the database is upgraded. This answers `{"status":"ready"}` once it is, with the address and port of your installation:

```bash
curl -k https://localhost:8443/api/v2/ready
```

In AnsibleForms, **Help → About** shows the version that is running, and **Observability → Overview → Status** shows the health of the database, the schema and the other systems AnsibleForms depends on.

---

## Roll back

Going back to **7.11.0 or newer** only takes the old code: check out the version you ran before, which **Help → About** showed, with `git checkout <version>`, then rebuild and restart as in steps 2 and 3.

An **older release** also needs the backup made before the upgrade (see [Going back to an older release](index.html#going-back-to-an-older-release)):

1. Stop both processes with `pm2 stop ansibleforms ansibleforms-rte`, check out the old version and rebuild it as in step 2
2. Empty the database and load the backup, with `<folder>` the backup's folder and the database user of `persistent/.env`:

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   When a MySQL server with its own certificate is refused with `self-signed certificate in certificate chain`, add `--ssl-verify-server-cert=OFF`
3. Put its configuration and forms back, and remove the folder `roles` 7.11.0 added (below 7.9.0 also `categories` and `constants`):

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Start both processes again with `pm2 restart ansibleforms ansibleforms-rte`

**Back to 6.5**, which has no runner and refuses the config seed of 7, also remove the runner before you start the app: `pm2 delete ansibleforms-rte`, then `pm2 save`. Take `RTE_TOKEN` and `CONFIG_SEED_PATH` out of `persistent/.env`, and `ENCRYPTION_SECRET` too if you added it with 7: the backup's passwords were encrypted without it.
