---
layout: default
title: "Kubernetes"
parent: "Mise à niveau"
nav_order: 4
translated_from: 4fb1f962b09645a1999473388ee9fa0d045c6813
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
* **Enregistrez la base de données** hors du cluster aussi, comme [ci-dessous](#save-the-database) : un [retour arrière](#roll-back) la charge.
* **Votre fichier de valeurs est une copie complète** de celui du chart ? Il garde les anciennes images : voir d'abord [Votre fichier de valeurs](#your-values-file).
* **Lisez le [changelog](../changelog)** des versions entre la vôtre et la nouvelle.
* **Vous passez à une nouvelle version majeure ?** Suivez d'abord [Passer à la v7](../upgrade-7.html).
* **Lisez le [changelog](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) du chart** pour les changements des valeurs.
* **Avec des identifiants générés** (`secrets.generate`), sauvegardez le Secret `<release>-secrets` : `ENCRYPTION_SECRET` ne peut pas être récupéré.
* **Vous venez de la 6.5 ?** Le chart reçoit un runner et d'autres paramètres : voir d'abord [De la 6.5 à la 7](#from-65-to-7).
* **Vous venez de la 7.2 ?** Le runner du pod serveur change de mode : voir [De la 7.2 à la 7.3](#from-72-to-73).
* **Vous venez de la 7.6 ou d'une version antérieure ?** Le MySQL du chart passe de la 8.4 à la 9.7 : voir d'abord [De la 7.6 à la 7.7](#from-76-to-77).
* **Vous venez de la 7.8 ou d'une version antérieure ?** Le runner exécute chaque job dans son propre pod : voir [De la 7.8 à la 7.9](#from-78-to-79).
* **Vous venez de la 7.13 ou d'une version antérieure ?** Le root de MySQL reste ouvert à n'importe quel hôte tant que vous ne le fermez pas : voir [De la 7.13 à la 7.14](#from-713-to-714).
* **`config.yaml` est dans un ConfigMap** (`forms.configMap`) ? C'est obsolète depuis la 7.11.0 et ce n'est plus lu dans la 8.0 : conservez les rôles, les catégories et les constantes dans un dépôt utilisé pour eux.

### Enregistrer la base de données

Cette commande écrit la base de données du MySQL propre au chart dans un fichier. Sa dernière ligne est `-- Dump completed` quand il est complet :

```bash
kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
  sh -c 'exec mysqldump -uroot -p"$MYSQL_ROOT_PASSWORD" --single-transaction --databases AnsibleForms' > ansibleforms-before.sql
```

### Votre fichier de valeurs

Les versions des images font partie des valeurs du chart. Un fichier de valeurs qui les contient toutes, tel que `helm show values` l'écrit, fixe les images du jour où vous l'avez créé : la mise à niveau annonce la nouvelle version, mais l'ancienne continue de tourner. Ne gardez que les valeurs que vous avez changées. Cette commande les liste, ce sont les lignes qui commencent par `>` :

```bash
diff <(helm show values ansibleforms/ansibleforms --version <the version the file was made from>) my_values.yaml
```

Copiez ces lignes, sous leurs clés parentes, dans un nouveau fichier, et utilisez celui-ci désormais. Une image que vous avez choisie vous-même y a aussi sa place.

---

## De la 6.5 à la 7

Le chart 7 ajoute un runner à côté de l'application, et fait tourner les deux sous l'uid 1000. Son changelog donne toute la liste sous [Upgrading from 6.x](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/CHANGELOG.md) ; depuis la 7.9.0, ces points s'y ajoutent :

* Partez d'un fichier de valeurs avec [uniquement vos changements](#your-values-file) : un fichier complet de la 6.5 garde l'image 6.5, et des sondes qui ne vérifient pas la base de données
* Suivez les étapes de [De la 7.6 à la 7.7](#from-76-to-77) pour MySQL 9.7
* Laissez `ANSIBLE_PATH` sous `applications.server.env` : le runner reçoit les playbooks de l'application
* Ce que les playbooks lisent hors de leur dossier, comme des rôles, des collections ou un `ansible.cfg`, va dans `containers.rte.podPerJob.mounts` : chaque job s'exécute dans son propre pod
* Le serveur tourne en un seul exemplaire : supprimez un `replicas` supérieur à 1
* Avec Argo CD, Flux ou `helm template`, définissez `applications.server.env.ACCESS_TOKEN_SECRET` et `applications.rte.token`, que le chart ne peut pas y créer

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

## De la 7.13 à la 7.14

Le chart 7.14.0 ne ferme le root de MySQL que sur une nouvelle installation, et ingress-nginx n'a plus besoin d'annotations de votre part :

* **Le root de MySQL** : sur une installation faite par un chart jusqu'à la 7.13.0, root se connecte depuis n'importe quel hôte avec le mot de passe de la base de données de l'application. MySQL ne lit ces réglages que sur un répertoire de données vide, donc la mise à niveau n'y change rien et l'application continue de fonctionner. Fermez-le à la main, après une sauvegarde, avec les étapes de [Closing root on an existing install](https://github.com/ansibleforms/helm-charts/blob/main/charts/ansibleforms/README.md#closing-root-on-an-existing-install) dans le README du chart
* **Le mot de passe root** : ne définissez `applications.mysql.rootPassword` ou `containers.mysql.existingRootSecret` que comme la dernière de ces étapes. Ils ne changent pas le mot de passe dans MySQL, et les commandes de cette page se connectent avec celui qu'ils donnent
* **ingress-nginx** : le chart définit maintenant `proxy-body-size: 10g` et ne définit plus `rewrite-target`. Votre propre `proxy-body-size` dans `ingress.extraAnnotations` l'emporte toujours, retirez-en donc un qui serait plus bas (voir [Ouvrir AnsibleForms](../installation/kubernetes.html#7-open-ansibleforms))

Avec une base de données qui est la vôtre (`mysql.enabled: false`), seul le dernier point s'applique.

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

Attendez les nouveaux pods, puis listez les images qu'ils font tourner. Chaque image AnsibleForms doit avoir la nouvelle version ; une ancienne est encore fixée dans [votre fichier de valeurs](#your-values-file) :

```bash
kubectl -n ansibleforms get pods -w
kubectl -n ansibleforms get pods -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{range .spec.containers[*]}{.image}{" "}{end}{"\n"}{end}'
```

Le test du chart vérifie que la page web et le port de MySQL répondent. Il ne vérifie ni la version, ni la connexion des utilisateurs, ni le runner. Jusqu'au chart 7.13.0, il échoue quand `BASE_URL` est défini :

```bash
helm test ansibleforms --namespace ansibleforms --logs
```

MySQL met ses fichiers à niveau quand sa version change. Sur un disque lent ou avec une grande base de données, augmentez d'abord `containers.mysql.startup.failureThreshold`, pour que Kubernetes ne le redémarre pas à mi-chemin.

Dans AnsibleForms, **Aide → À propos** affiche la version en cours d'exécution, et **Observabilité → Vue d'ensemble → Statut** affiche l'état de santé de la base de données, du schéma et des autres systèmes dont AnsibleForms dépend.

---

## Revenir en arrière

Revenir à la **7.11.0 ou à une version plus récente** ne demande que l'ancien chart. Faites-le comme une mise à niveau, plutôt qu'avec `helm rollback` :

```bash
helm upgrade ansibleforms ansibleforms/ansibleforms \
  --namespace ansibleforms \
  --values my_values.yaml \
  --version <old chart version>
```

`helm rollback` ramène aussi l'ancienne image MySQL. De la 7.7.0 ou plus récente à la 7.6.x ou plus ancienne, c'est MySQL 8.4, qui refuse les fichiers de la 9.7 : Helm annonce un succès, mais MySQL ne démarre pas. Si vous l'avez déjà lancé, l'étape 5 ci-dessous remet MySQL en service.

Une **version plus ancienne** a aussi besoin de retrouver sa base de données et sa configuration (voir [Revenir à une version plus ancienne](index.html#going-back-to-an-older-release)) :

1. Trouvez la sauvegarde qu'AnsibleForms a faite avant la mise à niveau, décrite par *Before the upgrade to* et la nouvelle version :

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent/backups && grep -H description */meta.yaml'
   ```

2. Remettez en place son `config.yaml` et ses formulaires, et supprimez le dossier `roles` que la 7.11.0 a ajouté (sous la 7.9.0, aussi `categories` et `constants`), avec les changements qui y ont été faits depuis :

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-server -c server -- \
     sh -c 'cd /app/dist/persistent && cp backups/<folder>/config.yaml config.yaml && rm -rf roles && cp -r backups/<folder>/forms/. forms/'
   ```

3. Arrêtez l'application :

   ```bash
   kubectl -n ansibleforms scale deploy/ansibleforms-server --replicas=0
   kubectl -n ansibleforms wait --for=delete pod -l app.kubernetes.io/component=server --timeout=90s
   ```

4. Videz la base de données et chargez le fichier que vous avez [enregistré](#save-the-database) :

   ```bash
   kubectl -n ansibleforms exec deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" -e "DROP DATABASE AnsibleForms"'
   kubectl -n ansibleforms exec -i deploy/ansibleforms-mysql -- \
     sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD"' < ansibleforms-before.sql
   ```

5. Installez l'ancien chart, en gardant MySQL en 9.7, ce qui redémarre aussi l'application :

   ```bash
   helm upgrade ansibleforms ansibleforms/ansibleforms \
     --namespace ansibleforms \
     --values my_values.yaml \
     --version <old chart version> \
     --set containers.mysql.image=mysql:9.7
   ```

Gardez `containers.mysql.image: mysql:9.7` dans vos valeurs tant que vous utilisez un chart antérieur au 7.7.0.
