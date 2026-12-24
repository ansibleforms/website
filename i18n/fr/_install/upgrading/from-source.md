---
layout: default
title: "Depuis les sources"
parent: "Mise à niveau"
nav_order: 5
translated_from: 2d32c448ef7cb37eb010342e1fe6c1b4a2d523dc
---

# Depuis les sources
{: .no_toc }

Mettre à niveau une installation construite depuis les sources
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Une installation construite depuis les sources se met à niveau en récupérant la nouvelle version, en la reconstruisant et en redémarrant l'application. Vos paramètres, formulaires, playbooks, certificats et journaux sont stockés dans `server/persistent`, que Git et la construction ne modifient pas.

---

## Avant la mise à niveau

Préparez la mise à niveau pour pouvoir revenir en arrière si quelque chose se passe mal :

* **Faites une sauvegarde** sous **Paramètres → Sauvegardes**. La nouvelle version met à niveau le schéma de la base de données à son premier démarrage.
* **Lisez le [changelog](../changelog)** des versions entre la vôtre et la nouvelle.
* **Vous passez à une nouvelle version majeure ?** Suivez d'abord [Passer à la v7](../upgrade-7.html).
* **Vérifiez la version de Node.js** avec laquelle la nouvelle version est construite : `git show <version>:.nvmrc` l'affiche, après le `git fetch` de l'étape 1.
* **Installez le client MariaDB** (`mariadb-client`, ou `mariadb` sur RHEL) s'il manque : les sauvegardes en ont besoin, et AnsibleForms ne met pas la base de données à niveau avant d'en avoir fait une.
* **Vous venez de la 6.5 ?** Les playbooks s'exécutent sur un runner à part : voir aussi [De la 6.5 à la 7](#from-65-to-7).

---

## De la 6.5 à la 7

La 6.5 exécutait les playbooks dans l'application ; la 7 les exécute sur un runner, un second processus. Une seule fois, en plus des étapes ci-dessous :

1. Avant d'arrêter la 6.5, installez le client MariaDB et `sshpass`, faites la sauvegarde, et gardez une copie de tout le dossier `persistent`. La sauvegarde laisse de côté les playbooks, les certificats et `persistent/.env` :

   ```bash
   sudo apt-get install -y mariadb-client sshpass
   cp -a /srv/apps/ansibleforms/server/persistent ~/persistent-6.5
   ```

2. Passez à la version de Node.js de la nouvelle version, arrêtez l'application avec `pm2 stop ansibleforms`, et suivez les étapes 1 et 2 ci-dessous
3. Avant le premier démarrage, ajoutez `RTE_TOKEN` et `CONFIG_SEED_PATH` à `persistent/.env`, et créez le seed de configuration `persistent/seed.yaml`, tous deux comme le montre l'[installation](../installation/from-source.html#run)
4. À la place de l'étape 3 ci-dessous, démarrez l'application, puis le runner pour la première fois :

   ```bash
   cd /srv/apps/ansibleforms/server
   pm2 restart ansibleforms
   AF_ROLE=rte RTE_MODE=inbound RTE_FILES=local PORT=8010 HTTPS=0 LISTEN_HOST=127.0.0.1 \
     NODE_ENV=production pm2 start index.js --name ansibleforms-rte
   pm2 save
   ```

Un administrateur qui a encore le mot de passe par défaut en choisit un nouveau à sa prochaine connexion. `ADMIN_PASSWORD` ne change pas un administrateur qui existe.

---

## 1. Récupérer la nouvelle version

Récupérez les tags de version et passez sur la version souhaitée. Les tags de version portent le numéro de version, et `git tag` les liste ; la branche `main` peut contenir des changements qui ne sont pas encore publiés :

```bash
cd /srv/apps/ansibleforms
git fetch --tags
git checkout <version>
```

---

## 2. Reconstruire

Reconstruisez avec les trois mêmes étapes qu'à l'installation. Reconstruisez d'abord le client :

```bash
cd client
npm ci
npm run build
```

Mettez ensuite à jour les dépendances du serveur :

```bash
cd ../server
npm ci --omit=dev
```

Enfin, copiez à nouveau le client reconstruit dans le dossier `views` du serveur :

```bash
rm -rf views
mkdir views
cp -r ../client/dist/. views/
```

Comparez `.env.example`, à la racine du dépôt, avec votre `persistent/.env` pour reprendre les paramètres que la version ajoute.

---

## 3. Redémarrer

Redémarrez l'application et son runner, le [runner Node](../rte/run.html) (le même serveur avec `AF_ROLE=rte`), pour charger le nouveau code. Le schéma de la base de données est mis à niveau au premier démarrage :

```bash
pm2 restart ansibleforms ansibleforms-rte
```

Si vous venez de la 7.2, le runner tournait en mode base de données, avec les paramètres de base de données et `RTE_URL`, obsolète en 7.3.0 et supprimé en 8.0.0. Redémarrez-le en mode entrant, et déclarez-le avec un identifiant AnsibleForms dans le seed ou sous **Connexions → Runners**, comme le montre l'[installation](../installation/from-source.html#run) : `pm2 delete ansibleforms-rte`, puis sa commande `pm2 start`.

Si vous faites tourner l'application sans PM2, arrêtez `npm run start` et le processus du runner, et relancez-les.

---

## 4. Vérifier la mise à niveau

Suivez le journal de l'application pendant son démarrage :

```bash
pm2 logs ansibleforms
```

La version seule ne dit pas que la base de données est mise à niveau. Cette commande répond `{"status":"ready"}` une fois qu'elle l'est, avec l'adresse et le port de votre installation :

```bash
curl -k https://localhost:8443/api/v2/ready
```

Dans AnsibleForms, **Aide → À propos** affiche la version en cours d'exécution, et **Observabilité → Vue d'ensemble → Statut** affiche l'état de santé de la base de données, du schéma et des autres systèmes dont AnsibleForms dépend.

---

## Revenir en arrière

Revenir à la **7.11.0 ou à une version plus récente** ne demande que l'ancien code : passez sur la version que vous utilisiez avant, celle qu'affichait **Aide → À propos**, avec `git checkout <version>`, puis reconstruisez et redémarrez comme aux étapes 2 et 3.

Une **version plus ancienne** a aussi besoin de la sauvegarde faite avant la mise à niveau (voir [Revenir à une version plus ancienne](index.html#going-back-to-an-older-release)) :

1. Arrêtez les deux processus avec `pm2 stop ansibleforms ansibleforms-rte`, passez sur l'ancienne version et reconstruisez-la comme à l'étape 2
2. Videz la base de données et chargez la sauvegarde, `<folder>` étant le dossier de la sauvegarde, avec l'utilisateur de base de données de `persistent/.env` :

   ```bash
   cd /srv/apps/ansibleforms/server/persistent
   mariadb -h <host> -u <user> -p -e 'DROP DATABASE AnsibleForms; CREATE DATABASE AnsibleForms'
   mariadb -h <host> -u <user> -p AnsibleForms < backups/<folder>/ansibleforms.sql
   ```

   Quand un serveur MySQL avec son propre certificat est refusé avec `self-signed certificate in certificate chain`, ajoutez `--ssl-verify-server-cert=OFF`
3. Remettez en place sa configuration et ses formulaires, et supprimez le dossier `roles` que la 7.11.0 a ajouté (sous la 7.9.0, aussi `categories` et `constants`) :

   ```bash
   cp backups/<folder>/config.yaml config.yaml
   cp -r backups/<folder>/forms/. forms/
   rm -rf roles
   ```

4. Redémarrez les deux processus avec `pm2 restart ansibleforms ansibleforms-rte`

**Pour revenir à la 6.5**, qui n'a pas de runner et refuse le seed de configuration de la 7, supprimez aussi le runner avant de démarrer l'application : `pm2 delete ansibleforms-rte`, puis `pm2 save`. Retirez `RTE_TOKEN` et `CONFIG_SEED_PATH` de `persistent/.env`, et aussi `ENCRYPTION_SECRET` si vous l'avez ajouté avec la 7 : les mots de passe de la sauvegarde ont été chiffrés sans lui.
