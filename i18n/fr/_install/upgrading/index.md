---
layout: default
title: "Mise à niveau"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 340923d9908e6789983cba2eb45ec50bc5016499
---

# Mise à niveau
{: .no_toc }

Passer AnsibleForms à une version plus récente
{: .fs-6 .fw-300 }

---

Pour les administrateurs d'une instance en service : passer à une version plus récente, avec la méthode utilisée pour l'installer.

---

## Dans cette section

La procédure de mise à niveau dépend de la façon dont vous avez installé AnsibleForms. Chaque méthode est décrite sur sa propre page :

| Page | Contenu |
|---|---|
| [Passer à la v7](../upgrade-7.html) | Ce qu'il faut changer encore en 6.5, avant de passer à la 7 |
| [Avec l'installateur](../installation/installer.html#upgrade) | `ansibleforms-installer upgrade`, pour une installation que l'installateur a faite ou qu'il peut reprendre : sauvegarde, notes de version et retour arrière |
| [Docker](docker.html) | Récupérer la nouvelle image et recréer le conteneur avec les mêmes paramètres |
| [Docker Compose](docker-compose.html) | Récupérer la nouvelle image et redémarrer le projet docker-compose |
| [Depuis les sources](from-source.html) | Récupérer le nouveau code, le reconstruire et redémarrer l'application |
| [Kubernetes](kubernetes.html) | Rafraîchir le dépôt du chart et lancer `helm upgrade` avec vos valeurs |

{: .note }
> **Sauvegardez d'abord** Faites une sauvegarde avant la mise à niveau (**Paramètres → Sauvegardes**). Le schéma de la base de données est mis à niveau au premier démarrage de la nouvelle version, la sauvegarde est donc votre point de retour si quelque chose se passe mal. Depuis la 7.3.0, le worker en fait aussi une lui-même avant de mettre à niveau depuis une version plus ancienne, nommée d'après la version, sauf si [`UPGRADE_BACKUP`](../customization/retention.html#env_UPGRADE_BACKUP) vaut `0`.

La version que vous recevez dépend du tag d'image que vous utilisez : `latest` suit la version majeure la plus récente, tandis qu'un tag comme `7` reste sur cette version majeure. Tous les tags sont listés sous [Tags d'image](../installation/#image-tags).

---

## De la 7.13 à la 7.14

La 7.14.0 regroupe les paramètres selon leur usage, et quelques-uns ont disparu ou se lisent autrement. Vérifiez ces points après la mise à niveau, quelle que soit la méthode :

* **Paramètres déplacés** : les paramètres des jobs ont leur propre page, **Paramètres > Système > Jobs**, et ceux de la connexion, des jetons, de HTTPS, des en-têtes et des expressions sont sous **Paramètres > Système > Sécurité**. **SSH**, **Assistant de chat** et **MCP** sont passés de **Connexions** à **Système**. Leurs valeurs restent telles quelles
* **Le niveau de journalisation de la console** : la console suit [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL). Si `LOG_CONSOLE_LEVEL` (`notice` quand elle n'est pas définie) en différait, `docker logs` et `kubectl logs` affichent plus ou moins de lignes qu'avant
* **Le filtre de la sortie des jobs** : sa valeur par défaut est le mot `low`, et non plus le texte `[low]`. Une valeur que vous avez définie vous-même reste (voir [Suivre un job](../jobs/following.html#follow-a-job))
* **La recherche du journal du serveur** : elle cherche le texte que vous saisissez, et non plus une expression régulière

Quatre variables ne sont plus lues. Retirez-les de l'environnement : celle qui est encore définie est nommée dans le journal au démarrage, et celle du `controller_general:` d'un dépôt est ignorée et nommée dans la sortie du pull :

| Variable | Ce qui vaut maintenant |
|---|---|
| `LOG_CONSOLE_LEVEL` | `LOG_LEVEL` est aussi le niveau de la console |
| `JOBS_LIST_SIZE` | La liste des jobs affiche tous les jobs, par pages |
| `LOG_VIEW_LINES` | Le journal du serveur affiche toutes les lignes, par pages |
| `RTE_FILES_MAX_MB` | Les dossiers envoyés à un runner n'ont pas de limite de taille |

Les anciennes adresses des pages déplacées sont introuvables, sans redirection. Modifiez les favoris et les liens qui les utilisent :

| Jusqu'à la 7.13 | Depuis la 7.14.0 |
|---|---|
| `/settings/general/authentication` | `/settings/security` |
| `/settings/general/security` | `/settings/security`, ou `/settings/jobs` pour la validation au lancement, les extravars à masquer et les champs de l'utilisateur |
| `/settings/general/jobs` | `/settings/jobs`, ou `/settings/general/folders` pour les dossiers |
| `/settings/environment` | `/settings/labels` |
| `/observability/resources` | `/observability/compute`, `/observability/memory`, `/observability/network` et `/observability/storage` |
| `/observability/summary/<tab>` | `/observability/jobs/<tab>` |

---

## Revenir à une version plus ancienne

Une version plus ancienne démarre sur une base de données qu'une plus récente a mise à niveau, et peut sembler en bonne santé, mais elle ne retrouve plus tout ce que la mise à niveau a déplacé. Ce que vous restaurez dépend de la version à laquelle vous revenez :

| Retour à la | Ce qu'il faut restaurer | Pourquoi |
|---|---|---|
| 7.11.0 ou plus récente | Rien | Ces versions lisent la même base de données et les mêmes fichiers |
| 7.8.0 à 7.10.x | Le `config.yaml` de la sauvegarde, ou toute la sauvegarde | Les rôles sont passés de `config.yaml` à un dossier à part dans la 7.11.0, les catégories et les constantes dans la 7.9.0. Sans eux, il n'y a pas de formulaires, et aucun job ne s'exécute |
| 7.7.x ou plus ancienne | Toute la sauvegarde | La 7.8.0 a aussi changé la façon dont une planification unique garde son moment, et la 7.6.0 a renommé une colonne des paramètres |
| 6.5 | Toute la sauvegarde | Les connexions AWX, les paramètres mail et les définitions de sources de données ont été déplacés ou ont disparu, et la 6.5 affiche sa page de schéma au lieu des formulaires |

Utilisez une sauvegarde faite **avant** la mise à niveau : la vôtre, ou celle qu'AnsibleForms fait lui-même avant de mettre à niveau la base de données, depuis la 7.3.0, décrite par *Before the upgrade to* et la nouvelle version. Depuis la 7.15.0, la conservation finit par supprimer cette dernière : téléchargez-la si vous pouvez en avoir besoin plus tard. Une sauvegarde faite sur la nouvelle version contient un `config.yaml` vide. Tout ce qui a été enregistré après la sauvegarde, jobs compris, est perdu avec une restauration complète.

Trois points valent pour toutes les méthodes :

* **Videz d'abord la base de données**, puis chargez la sauvegarde : sinon, les tables que seule la version plus récente possède resteraient, et perturberaient la prochaine mise à niveau
* **Supprimez le dossier `roles`** une fois `config.yaml` remis en place, quand vous descendez sous la 7.11.0, et aussi `categories` et `constants` sous la 7.9.0, jamais en 7.9 ou 7.10, qui les utilisent : la version plus ancienne ignore ce que vous supprimez, mais la prochaine mise à niveau les utiliserait à la place de votre `config.yaml`
* **Gardez MySQL en 9.7** si la mise à niveau l'y a fait passer : MySQL 8.4 refuse de démarrer sur les fichiers de la 9.7, alors que les versions plus anciennes d'AnsibleForms tournent avec la 9.7

Les étapes de chaque méthode sont sous **Revenir en arrière** sur sa page : [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Depuis les sources](from-source.html#roll-back) et [Kubernetes](kubernetes.html#roll-back). L'[installateur](../installation/installer.html#load-a-backup-by-hand) propose son propre retour arrière quand la nouvelle version ne répond pas, qui restaure la base de données et, depuis l'installateur 7.14.0, le `config.yaml` d'une version antérieure à la 7.11.0. Une base de données externe sur Kubernetes est à restaurer par vous.
