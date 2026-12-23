---
layout: default
title: "Kubernetes"
parent: "Mise à niveau"
nav_order: 4
translated_from: 06ca93b0794bea35157131a67d87d5960d8f503b
---

# Kubernetes
{: .no_toc }

Mettre à niveau une installation faite avec le chart Helm
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Chaque version du chart déploie une version d'AnsibleForms. Une mise à niveau installe une version plus récente du chart avec vos valeurs existantes ; les données des volumes persistants sont conservées. Une mise à niveau qui ne change rien laisse les pods intacts.

---

## Avant la mise à niveau

Préparez la mise à niveau pour pouvoir revenir en arrière si quelque chose se passe mal :

* **Faites une sauvegarde** sous **Paramètres → Sauvegardes**. La nouvelle version met à niveau le schéma de la base de données à son premier démarrage.
* **Lisez le [changelog](../changelog)** des versions entre la vôtre et la nouvelle.
* **Vous passez à une nouvelle version majeure ?** Suivez d'abord [Passer à la v7](../upgrade-7.html).
* **Lisez le [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) du chart** pour les changements des valeurs.
* **Avec des identifiants générés** (`secrets.generate`), sauvegardez le Secret `<release>-secrets` : `ENCRYPTION_SECRET` ne peut pas être récupéré.
* **Vous venez de la 7.2 ?** Le runner du pod serveur change de mode : voir [De la 7.2 à la 7.3](#from-72-to-73).
* **Vous venez de la 7.6 ou d'une version antérieure ?** Le MySQL du chart passe de la 8.4 à la 9.7 : voir d'abord [De la 7.6 à la 7.7](#from-76-to-77).
* **Vous venez de la 7.8 ?** Le runner exécute chaque job dans son propre pod : voir [De la 7.8 à la 7.9](#from-78-to-79).
* **`config.yaml` est dans un ConfigMap** (`forms.configMap`) ? C'est obsolète depuis la 7.11.0 et ce n'est plus lu dans la 8.0 : conservez les rôles, les catégories et les constantes dans un dépôt utilisé pour eux.

---

## De la 7.2 à la 7.3

Le chart 7.3.0 sort le runner placé à côté de l'application, le runner Node jusqu'au chart 7.9.0, du mode base de données, obsolète en 7.3.0 et supprimé en 8.0.0. L'application l'appelle sur `127.0.0.1` et garde un WebSocket ouvert (`RTE_MODE=inbound`, voir [Modes](../rte/modes.html)) :

* Le conteneur `rte` ne reçoit plus `DB_HOST`, `DB_USER`, `DB_PASSWORD`, `ENCRYPTION_SECRET` ni `RTE_URL`, et prend les fichiers du job sur le volume partagé (`RTE_FILES=local`)
* Le seed de configuration du chart déclare un identifiant AnsibleForms avec le jeton et l'adresse, et le runner, `rte_mode: inbound`, qui s'authentifie avec. Avec le seed du chart, il n'y a rien à faire
* Avec `containers.rte.seedRunner: false`, ou un seed de configuration à vous (`CONFIG_SEED_PATH`), le runner ne s'ajoute plus lui-même. Déclarez-le vous-même, dans votre seed ou sous **Connexions → Runners** : un identifiant AnsibleForms avec `http://127.0.0.1:<port>` et le jeton, et un runner de type AnsibleForms avec `rte_mode: inbound` qui le nomme. Les notes que Helm affiche après la mise à niveau montrent comment faire

Depuis la 7.3.0, le chart installe aussi un runner à part, avec `runner.enabled` (voir [Un runner sur Kubernetes](../installation/kubernetes.html#a-runner-on-kubernetes)).

---

## De la 7.6 à la 7.7

Le chart 7.7.0 fait tourner MySQL 9.7, la version LTS qui suit la 8.4. La base de données se met à niveau sur place quand son pod redémarre, une fois que vous avez suivi ces étapes pendant qu'elle tourne encore en 8.4. Avec votre propre base de données (`mysql.enabled: false`), il n'y a rien à faire :

1. Sauvegardez la base de données, comme avant toute mise à niveau
2. Listez les utilisateurs qui se connectent encore avec `mysql_native_password`, que MySQL 9 n'a plus, et passez chacun d'eux à `caching_sha2_password` avec son propre mot de passe (`kubectl -n ansibleforms get deploy` donne le nom de celui de MySQL) :

   ```bash
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "SELECT user, host FROM mysql.user WHERE plugin='mysql_native_password';"
   kubectl -n ansibleforms exec -it deploy/<mysql deployment> -- mysql -uroot -p -e "ALTER USER '<user>'@'<host>' IDENTIFIED WITH caching_sha2_password BY '<its password>';"
   ```

3. Retirez `mysql_native_password=ON` de `mysql.config` dans vos values si vous l'y avez ajouté : MySQL 9 refuse de démarrer avec ce réglage
4. Mettez la release à niveau. Pour rester en 8.4 pour l'instant, définissez `containers.mysql.image: mysql:8.4` dans vos values

---

## De la 7.8 à la 7.9

Le chart 7.9.0 exécute le [runner AnsibleForms](../rte/runner/) à la place du runner Node, chaque job dans son propre pod (voir [Choisir l'image EE](../installation/kubernetes.html#4-choose-the-ee-image)) :

* Fichiers du playbook sur le volume partagé : dans son dépôt ou dans `containers.rte.podPerJob.mounts`
* `containers.rte.podPerJob.enabled: false` garde le runner Node, chaque job dans son conteneur comme avant
* `keepOnUninstall` garde les volumes et les clés lors de `helm uninstall`, voir [Désinstallation](../installation/kubernetes.html#uninstalling)

### Playbooks qui utilisent des rôles ou des collections du volume

Sous Docker chaque job reçoit les rôles et collections du volume, dans `/etc/ansible/roles` et `/etc/ansible/collections`. Sous Kubernetes le pod d'un job ne monte que ce que liste [`containers.rte.podPerJob.mounts`](../installation/kubernetes.html#4-choose-the-ee-image) : un playbook qui s'en sert échoue.

Montez-les dans le pod de chaque job, en lecture seule, dans votre fichier de valeurs :

```yaml
containers:
  rte:
    podPerJob:
      mounts:
        - path: /app/dist/persistent/ansible/roles          # dans le conteneur rte
          mountPath: /etc/ansible/roles                     # dans le pod de chaque job
        - path: /app/dist/persistent/ansible/collections
          mountPath: /etc/ansible/collections
```

Un chemin doit d'abord exister sur le volume, sinon Kubernetes crée un dossier vide de root : en `ansible.cfg`, il casse chaque job.

---

## 1. Trouver la nouvelle version du chart

Rafraîchissez le dépôt du chart et listez les versions disponibles :

```bash
helm repo update
helm search repo ansibleforms/ansibleforms --versions
```

---

## 2. Mettre à niveau la release

Lancez la même commande `helm upgrade` qu'à l'installation, avec votre fichier de valeurs et la nouvelle version du chart :

```bash
helm upgrade --install ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <chart version>
```

Avec le registre OCI, utilisez `oci://ghcr.io/ansibleforms/charts/ansibleforms` comme chart.

---

## 3. Vérifier la mise à niveau

Attendez les nouveaux pods, puis lancez le test du chart, qui vérifie à la fois le serveur web et la connexion à la base de données :

```bash
kubectl -n ansibleforms get pods -w
helm test ansibleforms --namespace ansibleforms --logs
```

Dans AnsibleForms, **Aide → À propos** affiche la version en cours d'exécution, et **Paramètres → Statut** affiche l'état de santé de la base de données, du schéma et des autres systèmes dont AnsibleForms dépend.

---

## Revenir en arrière

Helm conserve l'historique de la release. Pour revenir à la révision précédente :

```bash
helm history ansibleforms --namespace ansibleforms
helm rollback ansibleforms --namespace ansibleforms
```

Si elle ne démarre pas sur la base de données mise à niveau, restaurez votre sauvegarde (voir le [README](https://github.com/ansibleforms/helm-charts/tree/main/charts/ansibleforms) du chart).
