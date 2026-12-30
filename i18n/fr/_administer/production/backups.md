---
layout: default
title: "Sauvegardes"
nav_order: 6
redirect_from:
  - /production/backups-and-logs.html
translated_from: bcdd491ac62c7e80be847814314e9cb0d815c764
---

# Sauvegardes
{: .no_toc }

Les sauvegardes nocturnes, leur contenu, les restaurations, et ce qu'il faut conserver d'autre
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce qu'il faut sauvegarder

La sauvegarde nocturne couvre la base de données et les fichiers locaux du concepteur. Le reste est à copier par vos soins :

| Quoi | Dans la sauvegarde nocturne | Que faire |
|---|---|---|
| La base de données | Oui | Rien |
| Les formulaires, rôles, catégories, constantes, workflows, fichiers de variables et inventaires locaux | Oui | Rien |
| Le fichier d'environnement des pages de paramètres, `.env` | Oui, sans ses secrets maîtres | Conserver les secrets, comme ci-dessous |
| `ENCRYPTION_SECRET` et `ACCESS_TOKEN_SECRET` | Jamais, par conception | Les conserver dans votre gestionnaire de secrets : sans le secret de chiffrement, les identifiants d'une sauvegarde ne peuvent pas être lus |
| Les sauvegardes elles-mêmes | Non : elles sont sur le même volume que l'instance | Copier [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) sur un autre hôte, ou les [télécharger](#download-and-import) |
| Les playbooks locaux, les fichiers téléversés, les certificats et les journaux | Non | Sauvegarder le [dossier persistant](../how-it-works.html#in-the-persistent-folder), ou conserver les playbooks dans un dépôt |
| La clé SSH et les hôtes connus | Non | Sauvegarder le dossier `.ssh` de [`HOME_PATH`](../customization/paths.html#env_HOME_PATH) |
| Les clones des dépôts git | Non : ils peuvent être clonés à nouveau | **Pousser** ce qui attend de l'être, car une modification non poussée n'existe que dans le clone |

Avec le projet Docker Compose, une copie de tout le dossier `data/` contient tous les fichiers, y compris la clé SSH, les fonctions personnalisées et les rôles et collections Ansible.

---

## Sauvegardes nocturnes

AnsibleForms se sauvegarde chaque nuit à minuit, dans le fuseau horaire de [`LOG_TZ`](../customization/logging.html#env_LOG_TZ) (UTC par défaut). Depuis la 7.8.0, c'est la tâche système **Sauvegarder la base de données**, dont un admin modifie l'heure sous **Jobs > Système** ([`NIGHTLY_BACKUP_CRON`](../customization/system-tasks.html#env_NIGHTLY_BACKUP_CRON)) ; voir [Tâches système](../jobs/system-tasks.html). Ces paramètres la pilotent :

| Variable | Défaut | Signification |
|----------|---------|---------|
| [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH) | `%PERSISTENT_FOLDER%/backups` | Où les sauvegardes sont écrites, chacune dans un dossier horodaté |
| [`NIGHTLY_BACKUP_RETENTION`](../customization/retention.html#env_NIGHTLY_BACKUP_RETENTION) | `30` | Combien de sauvegardes automatiques sont conservées, les nocturnes et celles d'avant une mise à jour, `0` les garde toutes ; la valeur par défaut était `7` jusqu'à la 7.5 |
| [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) | `mariadb-dump --ssl-verify-server-cert=OFF` | La commande qui fait le dump de la base de données |
| [`MYSQL_COMMAND`](../customization/retention.html#env_MYSQL_COMMAND) | `mariadb --ssl-verify-server-cert=OFF` | La commande qui rejoue un dump lors d'une restauration |
| [`BACKUP_COMMAND_TIMEOUT_SECONDS`](../customization/retention.html#env_BACKUP_COMMAND_TIMEOUT_SECONDS) | `3600` | Combien de temps le dump et la restauration peuvent durer |

Les utilisateurs ayant l'option de rôle `allowBackupOps` peuvent aussi faire une sauvegarde à tout moment avec **Créer une sauvegarde** sur la page **Sauvegardes**. Seules ces sauvegardes automatiques sont supprimées par la conservation, et seules les sauvegardes avec un dump utilisable y sont comptées, si bien qu'une série de nuits en échec n'évince jamais la dernière bonne.

Avant qu'une mise à jour ne modifie la base de données, le worker fait d'abord une sauvegarde normale, une fois par version, nommée *Before the upgrade to &lt;version&gt;*. Elle apparaît sur la page **Sauvegardes**. Depuis la 7.15.0, la conservation la compte et la supprime avec les nocturnes ; avant, elle n'était jamais supprimée. Si elle échoue (pas d'outil de dump, `BACKUP_PATH` non accessible en écriture), la mise à jour s'arrête et explique pourquoi, afin que l'application ne démarre jamais sur une base à moitié mise à jour. [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP)`=0` met à jour sans sauvegarde.

Les commandes peuvent être des wrappers comme `docker exec <container> mysqldump`, si leur premier mot existe localement. Depuis la 7.3.0, elles s'exécutent sans shell : les guillemets et `$NAME` provenant de l'environnement de la commande fonctionnent, mais `;`, `|`, `&&`, `>` et `<` sont refusés.

---

## Droits sur la base de données

Le dump s'exécute en tant que [`DB_USER`](../customization/server.html#env_DB_USER), et n'a pas besoin de plus de droits que l'application elle-même :

```sql
CREATE USER 'ansibleforms'@'%' IDENTIFIED BY '<password>';
GRANT ALL PRIVILEGES ON `AnsibleForms`.* TO 'ansibleforms'@'%';
```

Le dump est fait avec `--no-tablespaces`, si bien que le droit `PROCESS` au niveau du serveur n'est pas nécessaire, et il ignore les tables qui décrivent les processus en cours (`nodes`, `cache_epochs`, `designer_lock`, `runner_leases`, `runner_checks`). La restauration le rejoue avec le même utilisateur. La page **Statut** affiche un avertissement sur sa vérification **Utilisateur de la base de données** quand l'utilisateur a des droits sur toutes les bases, comme `root`.

---

## Contenu d'une sauvegarde

Chaque sauvegarde est un dossier sous `BACKUP_PATH`, nommé d'après son horodatage UTC (`YYYYMMDDHHmmss`), qui contient :

| Fichier | Contenu |
|------|---------|
| `ansibleforms.sql` | Le dump de la base de données `AnsibleForms` : utilisateurs, groupes, identifiants, jobs, paramètres, le journal d'audit |
| `config.yaml` | Le fichier situé à [`CONFIG_PATH`](../customization/paths.html#env_CONFIG_PATH), obsolète depuis la 7.11.0, tant qu'il existe |
| `forms/` | Le dossier situé à [`FORMS_FOLDER_PATH`](../customization/paths.html#env_FORMS_FOLDER_PATH) |
| `roles/`, `categories/`, `constants/` | Les dossiers situés à [`ROLES_PATH`](../customization/paths.html#env_ROLES_PATH), [`CATEGORIES_PATH`](../customization/paths.html#env_CATEGORIES_PATH) et [`CONSTANTS_PATH`](../customization/paths.html#env_CONSTANTS_PATH), depuis la 7.11.0 |
| `workflows/`, `vars/`, `inventories/` | Les dossiers situés à [`WORKFLOWS_PATH`](../customization/paths.html#env_WORKFLOWS_PATH), [`VARS_FILES_PATH`](../customization/paths.html#env_VARS_FILES_PATH) et [`INVENTORY_PATH`](../customization/paths.html#env_INVENTORY_PATH), depuis la 7.11.0 |
| `staging/` | Le dossier situé à [`FORMS_STAGING_PATH`](../customization/paths.html#env_FORMS_STAGING_PATH), depuis la 7.11.0 |
| `managed.env` | Le fichier d'environnement qu'écrivent les pages de paramètres, sans `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` ni `ACCESS_TOKEN_SECRET` |
| `meta.yaml` | La description de la sauvegarde |

Chaque dossier est accompagné de ses liens symboliques, listés dans `<folder>-links.json` ; un dossier non défini ou absent est omis. La page des sauvegardes montre un champ par dossier contenu.

Les playbooks de [`ANSIBLE_PATH`](../customization/paths.html#env_ANSIBLE_PATH) ne sont **pas** dans une sauvegarde : ils appartiennent au runner et peuvent être volumineux. Gardez-les dans un dépôt, ou sauvegardez vous-même ce dossier ou le volume persistant.

Une sauvegarde dont le dump échoue est supprimée et journalisée comme une erreur. La page **Statut** avertit quand il n'y a aucune sauvegarde ou quand la plus récente a plus de deux jours, signale un problème quand la plus récente n'a pas de dump utilisable, et vérifie que l'outil de dump existe.

[`OLD_BACKUP_DAYS`](../customization/retention.html#env_OLD_BACKUP_DAYS) conserve quant à elle les points de restauration du concepteur (60 jours par défaut).

---

## Télécharger et importer

Une sauvegarde quitte l'hôte, et y revient ou passe sur un autre hôte, sous forme d'un seul fichier `.tar.gz` depuis la page **Sauvegardes** :

| Action | Ce qu'elle fait |
|---|---|
| **Télécharger** | Dans le menu de la ligne d'une sauvegarde et sur sa page, depuis la 7.4.0. Enregistre le dossier de la sauvegarde sous `ansibleforms-backup-<folder>.tar.gz`. |
| **Importer une sauvegarde** | Au-dessus de la liste, depuis la 7.11.0. Prend un fichier téléchargé et une description facultative, qui remplace celle de l'archive, et l'ajoute à la liste comme nouvelle sauvegarde. Rien n'est encore restauré. |

Un import accepte 10 GiB au plus, et 20 GiB une fois décompressé. Une archive qui n'est pas une sauvegarde faite par AnsibleForms, ou qui n'a pas de dump de base de données, est refusée. Les deux actions sont écrites dans le [journal d'audit](../observability/audit-log.html). Un fichier téléchargé contient toute la base de données et le fichier d'environnement avec ses autres identifiants, comme `DB_PASSWORD` : protégez-le donc autant que l'instance elle-même.

---

## Restaurer une sauvegarde

Restaurez depuis la [page **Sauvegardes**](../gui/administration.html#restore), avec **Créer une nouvelle sauvegarde avant la restauration** coché. Une restauration :

* rejoue `ansibleforms.sql`, qui remplace toute la base de données ; depuis la 7.3.0, une sauvegarde d'une version plus ancienne est ensuite mise à jour à nouveau, comme au démarrage d'une nouvelle version, et un patch qui échoue est signalé. Depuis la 7.14.0, les tables que la sauvegarde ne contient pas, ajoutées par une version plus récente, sont supprimées avant cette mise à jour, sans quoi le jeton d'une connexion AWX et l'identifiant du serveur mail pouvaient être perdus
* recopie `config.yaml` quand la sauvegarde en contient un, et remplace chaque dossier qu'elle contient par sa copie : les fichiers absents de la sauvegarde sont supprimés au lieu d'être conservés, les liens et le mode du dossier restent, et une copie qui échoue remet le dossier dans son état précédent. Un dossier que la sauvegarde ne contient pas, comme dans une sauvegarde d'avant la 7.11.0 qui ne contient que les formulaires, reste tel quel
* ne restaure **pas** `managed.env`, car il décrit l'hôte d'où provient la sauvegarde. Le bouton **Restaurer l'environnement** le remet en place à la demande, conserve le fichier actuel sous `.env.bak`, et nécessite un redémarrage.

Pour revenir à une version plus ancienne, restaurez la sauvegarde pendant que **cette** version tourne, ou à la main, jamais avec la plus récente, qui remet aussitôt la base de données à niveau : voir [Revenir à une version plus ancienne](../upgrading/index.html#going-back-to-an-older-release).

Une sauvegarde sans dump utilisable est refusée ; depuis la 7.14.0, une sauvegarde dont le dump est tronqué l'est aussi, avant toute modification. Une restauration qui échoue à mi-chemin laisse la base de données partiellement restaurée : corrigez la cause et relancez la restauration, avant qu'AnsibleForms ne redémarre.

Les jobs qui étaient en cours au moment de la sauvegarde reviennent comme `abandoned`, puisque plus rien ne les suit.

Sur un nouvel hôte, définissez le même `ENCRYPTION_SECRET` avant de restaurer, sinon les identifiants stockés ne pourront pas être déchiffrés. Avec une autre clé, voir [Restaurer la sauvegarde](../security/secrets/backups-and-loss.html#restoring-it).
