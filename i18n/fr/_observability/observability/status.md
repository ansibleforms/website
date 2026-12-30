---
layout: default
title: "Statut"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Statut
{: .no_toc }

L'état de santé de l'instance et des systèmes dont elle dépend
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Vérifications

La page **Statut**, dans **Observabilité > Vue d'ensemble**, montre aux utilisateurs ayant l'option de rôle `showSettings` ou `showObservability` l'état de l'instance. Elle ne fait que lire, si bien que l'actualiser n'envoie jamais de mail et ne lance jamais de job. Elle a deux onglets, et le nombre de problèmes s'affiche sur le libellé de l'onglet **Vérifications**.

Chaque vérification est verte (sain), orange (attention requise) ou rouge (un problème), avec ses détails en dépliant la ligne :

| Vérification | Ce qu'elle examine |
|-------|------------------|
| Connexion à la base de données | La base de données répond |
| Utilisateur de la base de données | Orange quand l'utilisateur a des droits sur toutes les bases, comme `root`, au lieu de `AnsibleForms.*` uniquement |
| Schéma de base de données | Chaque table, colonne et index de cette version existe, et quel patch a échoué sinon ; orange quand il ne manque qu'un index |
| Planificateur | Un worker exécute les tâches système, et aucune d'elles n'a cessé d'être planifiée |
| Nœuds | Les processus dans la base de données, orange quand ils exécutent des versions différentes |
| Jobs | Les jobs en cours et les jobs en attente d'approbation, orange quand un job tourne depuis plus de 24 heures |
| Outils de sauvegarde | La commande de dump de [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) existe, et sa version |
| Dernière sauvegarde | Orange quand il n'y en a aucune ou que la plus récente a plus de deux jours, rouge quand elle n'a pas de dump utilisable |
| Verrou du designer | Qui détient le verrou du concepteur, orange quand il est détenu depuis plus de 8 heures |
| Dépôts | Rouge quand un dépôt a échoué ou n'a pas d'arbre de travail sur le disque |
| Seed de configuration | Le fichier de [seed de configuration](../seed/) est lisible et s'analyse, et son dernier rechargement a fonctionné |
| Coffres de secrets | Chaque coffre de secrets répond, orange quand le jeton d'un HashiCorp Vault expire dans les 7 jours |
| Runners | Chaque runner répond et peut exécuter des jobs, orange quand il n'y en a aucun ou aucun runner AnsibleForms par défaut |
| Expressions serveur | Orange quand [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) vaut `legacy` |
| Secrets | Orange quand `ENCRYPTION_SECRET` est la valeur publique par défaut ou que `ACCESS_TOKEN_SECRET` n'est pas défini |
| LDAP | Les serveurs de chaque annuaire LDAP activé sont joignables, sans s'y connecter. Orange quand l'un de plusieurs ne répond pas ou qu'un certificat TLS expire dans les 14 jours, rouge quand il a expiré |
| Stockage des jobs | La taille des tables de jobs, orange au-delà de 1 Go quand aucune conservation des jobs n'est définie |
| Dossiers accessibles en écriture | Chaque dossier configuré est accessible en écriture |
| Espace disque | Le disque qui contient les sauvegardes, orange à partir de 85 % d'occupation et rouge à partir de 95 % |

Un dépôt, un coffre de secrets ou un runner désactivé n'est pas vérifié, depuis la 7.13.0 : les détails de sa ligne le nomment.

---

## Informations

Des faits sur l'instance sans verdict, les premières choses que demande un échange avec le support : la version d'AnsibleForms, l'URL de base, la version et l'hôte de la base de données, la source de configuration, le seed de configuration, les paramètres de conservation, les méthodes d'authentification, le serveur du [canal mail](../notification-channels.html) actif, le niveau et le chemin des journaux, le temps de fonctionnement, le fuseau horaire, la version de Node.js et la plateforme.

La page lit `/api/v2/health`, qui nécessite un utilisateur connecté avec `showSettings` ou `showObservability`. Pour un système de supervision, utilisez plutôt les sondes et les métriques de la page [Supervision](../production/monitoring.html).
