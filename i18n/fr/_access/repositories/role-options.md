---
layout: default
title: "Options de rôle"
parent: "Rôles"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Options de rôle
{: .no_toc }

Ce qu'un rôle permet à ses membres, et comment se combinent les options de plusieurs rôles
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les admins : chaque option d'un [rôle](roles.html), ce qu'elle permet et qui l'a quand aucun rôle ne dit le contraire.

---

## Les options

Les `options` d'un rôle activent ou désactivent des fonctionnalités pour ses membres. La page du rôle les affiche en cinq groupes, chaque option avec un (i) qui explique ce qu'elle donne, le même texte que celui de la vue **Autorisations** du profil :

| Option | Permet à l'utilisateur de | Défaut |
|---|---|---|
| **Paramètres** | | |
| `showSettings` | Voir et modifier toutes les pages de paramètres ; le journal du serveur et les sauvegardes ont leurs propres options | Admins uniquement |
| `showAppearanceSettings` | Modifier les paramètres d'apparence, sans les autres paramètres (depuis la 7.3.0) | Désactivé |
| `showAccessSettings` | Gérer les utilisateurs, les groupes, les délégations et l'avertissement, dans la limite de ses propres droits, sans les autres paramètres (depuis la 7.13.0) | Désactivé |
| `showConnectionsSettings` | Gérer les paramètres de connexions (identifiants, runners et plus), ainsi que SSH, l'assistant de chat et MCP, sans les autres paramètres (depuis la 7.3.0) | Désactivé |
| `allowBackupOps` | Sauvegarder et restaurer la base de données | Admins uniquement |
| **Observabilité** | | |
| `showObservability` | Voir toutes les [pages d'observabilité](../observability/) sauf les deux journaux, sans les paramètres (depuis la 7.13.0) | Admins uniquement |
| `showLogs` | Voir le journal du serveur | Admins uniquement |
| `showAuditLog` | Voir le journal d'audit, sans les autres paramètres (depuis la 7.3.0) | Admins uniquement |
| **Designer** | | |
| `showDesigner` | Voir et utiliser le concepteur | Admins uniquement |
| `allowFormDesign` | Modifier les formulaires, les catégories et les constantes dans le concepteur. Sans elle, lecture seule (depuis la 7.3.0) | Activé |
| `designAllForms` | Voir et modifier tous les formulaires dans le concepteur. Sans elle, seulement les formulaires des rôles de l'utilisateur (depuis la 7.5.0) | Activé |
| `allowPlaybookDesign` | Modifier les playbooks dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `designAllPlaybooks` | Voir et modifier tous les playbooks dans le concepteur. Sans elle, seulement ceux qu'utilisent les formulaires de l'utilisateur ou qu'aucun formulaire n'utilise encore (depuis la 7.5.0) | Activé |
| `allowWorkflowDesign` | Modifier les workflows dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `designAllWorkflows` | Voir et modifier tous les workflows dans le concepteur. Sans elle, seulement ceux qu'utilisent les formulaires de l'utilisateur ou qu'aucun formulaire n'utilise encore (depuis la 7.5.0) | Activé |
| `allowInventoryDesign` | Modifier les inventaires dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `allowVarsFileDesign` | Modifier les fichiers de variables dans le concepteur : les enregistrer, créer, retirer et pousser. Sans elle, lecture seule | Activé |
| `allowRteDesign` | Modifier les [environnements d'exécution](../rte/designer.html) dans le concepteur. Sans elle, lecture seule (depuis la 7.8.0) | Activé |
| `allowRteBuild` | Construire les environnements d'exécution sur un [builder](../rte/builder.html) (depuis la 7.8.0) | Admins uniquement |
| `manageBuilders` | Ajouter, modifier, approuver, rejeter et retirer des builders (depuis la 7.8.0). Avant la 7.14.0, le serveur n'acceptait ces actions que d'un admin | Admins uniquement |
| **Jobs** | | |
| `showJobs` | Voir la page des jobs | Activé |
| `showAllJobLogs` | Voir les jobs de tous les utilisateurs, pas seulement les siens | Admins uniquement |
| `manageAllJobs` | Interrompre, supprimer et relancer les jobs de tous les utilisateurs ; supprimer et relancer nécessitent aussi les deux options ci-dessous (depuis la 7.3.0). Depuis la 7.14.0, seul un admin interrompt les jobs d'un formulaire avec `abortable: false` | Admins uniquement |
| `showExtravars` | Voir les extravars d'un formulaire et d'un job | Activé |
| `showDebugButtons` | Voir les boutons de débogage d'un formulaire | Activé |
| `showArtifacts` | Voir les artefacts d'un job : ce que renvoie un job AWX, ou ce qu'un playbook a collecté avec `set_stats` | Activé |
| `allowVerboseMode` | Exécuter des jobs en mode verbeux | Activé |
| `allowCheckMode` | Exécuter des jobs en [mode check](../jobs/actions.html#check-mode), une exécution à blanc (à partir de la 7.13.0) | Activé |
| `allowJobRelaunch` | Relancer un job avec les données de formulaire d'une exécution précédente | Admins uniquement |
| `allowJobDeletion` | Supprimer des jobs : les siens, ou ceux de tous les utilisateurs avec `manageAllJobs`. Sans elle, l'historique des jobs reste complet (depuis la 7.3.0) | Activé |
| `allowScheduledJobs` | Créer et gérer des planifications récurrentes et ponctuelles, sur la page **Planifications** (voir l'avertissement ci-dessous) | Admins uniquement |
| `allowPlannedJobs` | Planifier un job pour qu'il s'exécute une fois à une heure donnée (**Exécuter plus tard**) | Activé |
| `allowStoredJobs` | Enregistrer les données d'un formulaire et les recharger plus tard | Activé |
| `allowStoredJobsShare` | Partager un [job enregistré](../jobs/stored-jobs.html) avec d'autres utilisateurs, qui le chargent depuis le formulaire ; il reste le sien (depuis la 7.5.0) | Admins uniquement |
| `allowStoredJobsViewAll` | Voir et charger les jobs enregistrés que d'autres utilisateurs ont partagés (depuis la 7.5.0) | Admins uniquement |
| `allowFileUploads` | Téléverser des fichiers via les champs fichier d'un formulaire (depuis la 7.3.0) | Activé |
| `allowApprovalDelegation` | Confier ses approbations à un autre utilisateur pour un temps, dans [Profil > Approbations](../profile/approvals/delegating.html) (depuis la 7.12.0) | Activé |
| **Accès et intégrations** | | |
| `admin` | Être admin, comme les membres du rôle `admin` : tous les formulaires, le concepteur, les paramètres et les utilisateurs (depuis la 7.6.0) | Désactivé ; toujours activé pour `admin`, jamais pour `default` |
| `allowLogin` | Se connecter à AnsibleForms | Activé |
| `allowChat` | Utiliser l'[assistant de chat](../chat/), quand il est activé | Activé |
| `allowMcp` | Utiliser le [serveur MCP](../mcp/) depuis un agent IA, quand il est activé | Le `allowChat` du rôle |
| `allowApiTokens` | Créer des [jetons d'API](../profile/api-token.html) pour des scripts, jusqu'à la durée de vie maximale qu'autorise l'instance (depuis la 7.3.0) | Admins uniquement |
| `extendedTokenExpiration` | Créer aussi des jetons d'API qui n'expirent jamais ; nécessite `allowApiTokens` | Désactivé |

---

## Les options qui en incluent d'autres

Certaines options en incluent d'autres, et la page du rôle affiche celles qui sont incluses activées et grisées :

- **`showSettings`** donne aussi `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` et `showAuditLog`.
- **`manageAllJobs`** donne aussi `showAllJobLogs`, car agir sur les jobs de tous les utilisateurs suppose de les voir.
- **Les options de conception** ne comptent qu'avec `showDesigner`, et `extendedTokenExpiration` qu'avec `allowApiTokens`.
- **`allowStoredJobsShare`** et **`allowStoredJobsViewAll`** n'ont d'effet qu'avec `allowStoredJobs`.

Jusqu'à la 7.2.0, `showAllJobLogs` permettait aussi à un utilisateur d'interrompre et de supprimer les jobs qu'elle affichait ; depuis la 7.3.0, il faut `manageAllJobs`. Un rôle d'avant la 7.3.0 avec `extendedTokenExpiration` et sans `allowApiTokens` reçoit `allowApiTokens`, et garde donc ses jetons.

`designAllForms`, `designAllPlaybooks` et `designAllWorkflows` sont toujours activées pour les admins, et ce que le concepteur montre à un utilisateur sans elles est décrit dans [Concepteurs limités](../designer/#limited-designers).

`admin` rend admins les utilisateurs d'un rôle quel que soit son nom : ils reçoivent le rôle `admin` à la connexion, avec ses valeurs par défaut. Seul un admin l'active pour un rôle qui a des membres, ou ajoute des membres à un tel rôle, et un enregistrement des rôles qui retirerait l'administration à l'admin qui les enregistre est refusé.

---

## Comment se combinent plusieurs rôles

**Admins uniquement** signifie activé pour les utilisateurs qui ont le rôle `admin`, et désactivé pour tous les autres. Quand un utilisateur correspond à plusieurs rôles, les options se combinent comme suit :

- **Entre les rôles de l'utilisateur**, une option n'est activée que si tous les rôles qui la définissent sont d'accord : un `false` explicite l'emporte. `admin` est l'exception : un seul rôle qui la donne suffit.
- **Le rôle `default`** complète les options qu'aucun des autres rôles de l'utilisateur ne définit, il peut donc contenir des valeurs par défaut pour tous.
- **Les options définies nulle part** prennent la valeur par défaut du tableau.

`showExtraVars`, avec un V majuscule, est accepté comme autre orthographe de `showExtravars` ; quand l'une des deux orthographes vaut `false`, l'option est désactivée.

---

## Les options à accorder avec prudence

Deux options peuvent faire plus de dégâts que leur nom ne le laisse penser, l'une par ce qu'elle donne et l'autre par ce qu'elle retire.

{: .warning }
> Traitez `allowScheduledJobs` comme une option de niveau admin. Les planifications n'appartiennent pas à l'utilisateur qui les a créées : chaque utilisateur ayant l'option voit et peut modifier toutes les planifications. Une planification s'exécute aussi avec des droits d'admin, pour n'importe quel formulaire, quels que soient les accès propres de son créateur. Ne l'accordez qu'aux rôles auxquels vous feriez confiance comme admins.

{: .warning }
> `allowLogin: false` sur le rôle `default` bloque tous les utilisateurs dont les autres rôles ne définissent pas `allowLogin: true`, y compris les admins. Réaccordez-la sur les rôles qui doivent se connecter avant d'enregistrer. L'application refuse un enregistrement qui retirerait la connexion ou les paramètres à l'admin qui enregistre, mais pas aux autres admins, et une modification faite dans git n'est pas vérifiée sur ce point.
