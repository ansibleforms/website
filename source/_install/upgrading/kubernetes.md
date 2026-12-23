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
* **Read the [changelog](../changelog)** for the releases between your version and the new one.
* **Moving to a new major version?** Follow [Upgrading to v7](../upgrade-7.html) first.
* **Read the chart's [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md)** for changes to the values.
* **With generated credentials** (`secrets.generate`), back up the `<release>-secrets` Secret: `ENCRYPTION_SECRET` cannot be recovered.
* **Coming from 7.2?** The runner in the server pod changes mode: see [From 7.2 to 7.3](#from-72-to-73).
* **Coming from 7.6 or older?** The chart's MySQL moves from 8.4 to 9.7: see [From 7.6 to 7.7](#from-76-to-77) first.
* **Coming from 7.8?** The runner runs each job in a pod of its own: see [From 7.8 to 7.9](#from-78-to-79).
* **Is `config.yaml` in a ConfigMap** (`forms.configMap`)? It is deprecated from 7.11.0 and no longer read in 8.0: keep the roles, categories and constants in a repository used for them.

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

Wait for the new pods, then run the chart's test, which checks both the web server and the database connection:

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

In AnsibleForms, **Help → About** shows the version that is running, and **Settings → Status** shows the health of the database, the schema and the other systems AnsibleForms depends on.

---

## Roll back

Helm keeps the history of the release. To go back to the previous revision:

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

If it does not start on the upgraded database, restore your backup (see the chart's [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms)).
