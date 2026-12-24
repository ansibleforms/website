---
layout: default
title: "Mise à niveau"
nav_order: 3
has_children: true
has_toc: false
permalink: /upgrading/
translated_from: 08942d64c1313500c7436c9fc04e409984a17641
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

## Revenir à une version plus ancienne

Une version plus ancienne démarre sur une base de données qu'une plus récente a mise à niveau, et peut sembler en bonne santé, mais elle ne retrouve plus tout ce que la mise à niveau a déplacé. Ce que vous restaurez dépend de la version à laquelle vous revenez :

| Retour à la | Ce qu'il faut restaurer | Pourquoi |
|---|---|---|
| 7.11.0 ou plus récente | Rien | Ces versions lisent la même base de données et les mêmes fichiers |
| 7.8.0 à 7.10.x | Le `config.yaml` de la sauvegarde, ou toute la sauvegarde | Les rôles sont passés de `config.yaml` à un dossier à part dans la 7.11.0, les catégories et les constantes dans la 7.9.0. Sans eux, il n'y a pas de formulaires, et aucun job ne s'exécute |
| 7.7.x ou plus ancienne | Toute la sauvegarde | La 7.8.0 a aussi changé la façon dont une planification unique garde son moment, et la 7.6.0 a renommé une colonne des paramètres |
| 6.5 | Toute la sauvegarde | Les connexions AWX, les paramètres mail et les définitions de sources de données ont été déplacés ou ont disparu, et la 6.5 affiche sa page de schéma au lieu des formulaires |

Utilisez une sauvegarde faite **avant** la mise à niveau : la vôtre, ou celle qu'AnsibleForms fait lui-même avant de mettre à niveau la base de données, depuis la 7.3.0, décrite par *Before the upgrade to* et la nouvelle version. Une sauvegarde faite sur la nouvelle version contient un `config.yaml` vide. Tout ce qui a été enregistré après la sauvegarde, jobs compris, est perdu avec une restauration complète.

Trois points valent pour toutes les méthodes :

* **Videz d'abord la base de données**, puis chargez la sauvegarde : sinon, les tables que seule la version plus récente possède resteraient, et perturberaient la prochaine mise à niveau
* **Supprimez le dossier `roles`** une fois `config.yaml` remis en place, quand vous descendez sous la 7.11.0, et aussi `categories` et `constants` sous la 7.9.0, jamais en 7.9 ou 7.10, qui les utilisent : la version plus ancienne ignore ce que vous supprimez, mais la prochaine mise à niveau les utiliserait à la place de votre `config.yaml`
* **Gardez MySQL en 9.7** si la mise à niveau l'y a fait passer : MySQL 8.4 refuse de démarrer sur les fichiers de la 9.7, alors que les versions plus anciennes d'AnsibleForms tournent avec la 9.7

Les étapes de chaque méthode sont sous **Revenir en arrière** sur sa page : [Docker Compose](docker-compose.html#roll-back), [Docker](docker.html#roll-back), [Depuis les sources](from-source.html#roll-back) et [Kubernetes](kubernetes.html#roll-back). L'[installateur](../installation/installer.html#load-a-backup-by-hand) propose son propre retour arrière juste après une mise à niveau, qui restaure la base de données.
