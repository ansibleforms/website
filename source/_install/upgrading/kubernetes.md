---
layout: default
title: Kubernetes
parent: Upgrading
nav_order: 4
---

# Kubernetes
{: .no_toc }

Upgrade an installation made with the Helm chart
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Each chart version deploys one AnsibleForms release. An upgrade installs a newer chart version with your existing values; the data on the persistent volumes is preserved. An upgrade that changes nothing leaves the pods untouched.

---

## Before you upgrade

Prepare the upgrade so that you can go back if something goes wrong:

* **Take a backup** under **Settings → Backups**. The new release upgrades the database schema at its first start.
* **Save the database** outside the cluster as well, as [below](#save-the-database): a [rollback](#roll-back) loads it.
* **Is your values file a full copy** of the chart's? It keeps the old images: see [Your values file](#your-values-file) first.
* **Read the [changelog](../changelog)** for the releases between your version and the new one.
* **Moving to a new major version?** Follow [Upgrading to v7](../upgrade-7.html) first.
* **Read the chart's [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md)** for changes to the values.
* **With generated credentials** (`secrets.generate`), back up the `<release>-secrets` Secret: `ENCRYPTION_SECRET` cannot be recovered.
* **Coming from 6.5?** The chart gets a runner and other settings: see [From 6.5 to 7](#from-65-to-7) first.
* **Coming from 7.2?** The runner in the server pod changes mode: see [From 7.2 to 7.3](#from-72-to-73).
* **Coming from 7.6 or older?** The chart's MySQL moves from 8.4 to 9.7: see [From 7.6 to 7.7](#from-76-to-77) first.
* **Coming from 7.8 or older?** The runner runs each job in a pod of its own: see [From 7.8 to 7.9](#from-78-to-79).
* **Coming from 7.13 or older?** MySQL's root stays open to any host until you close it: see [From 7.13 to 7.14](#from-713-to-714).
* **Is `config.yaml` in a ConfigMap** (`forms.configMap`)? It is deprecated from 7.11.0 and no longer read in 8.0: keep the roles, categories and constants in a repository used for them.

### Save the database

This writes the chart's own MySQL database to a file. Its last line reads `-- Dump completed` when it is whole:

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### Your values file

The images' versions are among the chart's values. A values file that holds all of them, as `helm show values` writes it, pins the images of the day you made it: the upgrade reports the new version, but the old release keeps running. Keep only the values you changed. This lists them, as the lines that start with `>`:

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Copy those lines, under their parent keys, into a new file, and use that one from now on. An image you chose yourself belongs in it too.

---

## From 6.5 to 7

Chart 7 adds a runner next to the app, and runs both as uid 1000. Its changelog has the whole list under [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md); from 7.9.0 these points come on top:

* Start from a values file with [only your changes](#your-values-file): a full one of 6.5 keeps the 6.5 image, and probes that do not check the database
* Do the steps of [From 7.6 to 7.7](#from-76-to-77) for MySQL 9.7
* Leave `ANSIBLE_PATH` under `applications.server.env`: the runner gets the playbooks from the app
* What the playbooks read outside their folder, such as roles, collections or an `ansible.cfg`, goes in `containers.rte.podPerJob.mounts`: each job runs in a pod of its own
* The server runs once: remove a `replicas` above 1
* With Argo CD, Flux or `helm template`, set `applications.server.env.ACCESS_TOKEN_SECRET` and `applications.rte.token`, which the chart cannot make there

---

## From 7.2 to 7.3

Chart 7.3.0 moves the runner next to the app, the Node runner until chart 7.9.0, out of database mode, deprecated in 7.3.0 and removed in 8.0.0. The app dials it on `127.0.0.1` and keeps one WebSocket open (`RTE_MODE=inbound`, see [Modes](../rte/modes.html)):

* The `rte` container no longer gets `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` or `RTE_URL`, and takes the job's files from the shared volume (`RTE_FILES=local`)
* The chart's config seed declares an AnsibleForms credential with the token and the address, and the runner, `rte_mode: inbound`, that signs in with it. With the chart's seed, nothing is to do
* With `containers.rte.seedRunner: false`, or a config seed of your own (`CONFIG_SEED_PATH`), the runner no longer adds itself. Declare it yourself, in your seed or under **Connections → Runners**: an AnsibleForms credential with `http://127.0.0.1:<port>` and the token, and a runner of type AnsibleForms with `rte_mode: inbound` that names it. The notes Helm prints after the upgrade show how

The chart also installs a runner on its own since 7.3.0, with `runner.enabled` (see [A runner on Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## From 7.6 to 7.7

Chart 7.7.0 runs MySQL 9.7, the LTS release after 8.4. The database upgrades in place when its pod restarts, once you have done these steps while it still runs 8.4. With a database of your own (`mysql.enabled: false`), nothing is to do:

1. Back up the database, as before any upgrade
2. List the users that still sign in with `mysql_native_password`, which MySQL 9 no longer has, and move each of them to `caching_sha2_password` with its own password (`kubectl -n ansibleforms get deploy` names the MySQL one):

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Take `mysql_native_password=ON` out of `mysql.config` in your values if you added it: MySQL 9 refuses to start with it
4. Upgrade the release. To stay on 8.4 for now, set `containers.mysql.image: mysql:8.4` in your values

---

## From 7.8 to 7.9

Chart 7.9.0 runs the [AnsibleForms runner](../rte/runner/) in place of the Node runner, each job in a pod of its own (see [Choose the EE image](../installation/kubernetes.html#4-choose-the-ee-image)):

* A playbook's files on the shared volume go in its repository or in `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` keeps the Node runner, every job in its container as before
* `keepOnUninstall` keeps the volumes and the keys on `helm uninstall`, see [Uninstalling](../installation/kubernetes.html#uninstalling)

### Playbooks that use roles or collections from the volume

On Docker every job gets the volume's shared roles and collections, at `/etc/ansible/roles` and `/etc/ansible/collections`. On Kubernetes a job's pod mounts only what [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image) lists, so a playbook using them fails.

Mount both into every job's pod, read-only, in your values file:

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # in the rte container
          mountPath: /etc/ansible/roles                     # in each job's pod
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

A path must exist on the volume first, or Kubernetes makes it an empty root-owned folder: as `ansible.cfg`, that breaks every job.

---

## From 7.13 to 7.14

Chart 7.14.0 closes MySQL's root on a new install only, and ingress-nginx needs no annotations of your own any more:

* **MySQL's root**: on an install made by a chart up to 7.13.0, root signs in from any host with the app's database password. MySQL reads these settings on an empty data directory only, so the upgrade changes nothing there and the app goes on working. Close it by hand, after a backup, with the steps of [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) in the chart's README
* **The root password**: set `applications.mysql.rootPassword` or `containers.mysql.existingRootSecret` only as the last of those steps. They do not change the password in MySQL, and the commands of this page sign in with the one they give
* **ingress-nginx**: the chart now sets `proxy-body-size: 10g` and no longer sets `rewrite-target`. A `proxy-body-size` of your own in `ingress.extraAnnotations` still wins, so remove one that is lower (see [Open AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms))

With a database of your own (`mysql.enabled: false`), only the last point applies.

---

## 1. Find the new chart version

Refresh the chart repository and list the available chart versions:

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Upgrade the release

Run the same `helm upgrade` command as at installation, with your values file and the new chart version:

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

With the OCI registry, use `oci://ghcr.io/ansibleforms/charts/ansibleforms` as the chart.

---

## 3. Check the upgrade

Wait for the new pods, then list the images they run. Each AnsibleForms image must have the new version; an old one is still pinned in [your values file](#your-values-file):

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

The chart's test checks that the web page and MySQL's port answer. It does not check the version, the sign-in or the runner. Up to chart 7.13.0 it fails when `BASE_URL` is set:

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL upgrades its files when its version changes. On a slow disk or with a large database, raise `containers.mysql.startup.failureThreshold` first, so that Kubernetes does not restart it halfway.

In AnsibleForms, **Help → About** shows the version that is running, and **Observability → Overview → Status** shows the health of the database, the schema and the other systems AnsibleForms depends on.

---

## Roll back

Going back to **7.11.0 or newer** only takes the old chart. Run it as an upgrade, rather than with `helm rollback`:

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` also brings the old MySQL image back. From 7.7.0 or newer to 7.6.x or older that is MySQL 8.4, which refuses the files of 9.7: Helm reports a success, but MySQL does not start. If you ran it already, step 5 below brings MySQL back.

An **older release** also needs its database and configuration back (see [Going back to an older release](index.html#going-back-to-an-older-release)):

1. Find the backup AnsibleForms made before the upgrade, described as *Before the upgrade to* and the new version:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Put its `config.yaml` and forms back, and remove the folder `roles` 7.11.0 added (below 7.9.0 also `categories` and `constants`), with the changes made in them since:

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Stop the app:

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Empty the database and load the file you [saved](#save-the-database):

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Install the old chart, with MySQL kept on 9.7, which also starts the app again:

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Keep `containers.mysql.image: mysql:9.7` in your values as long as you run a chart older than 7.7.0.
