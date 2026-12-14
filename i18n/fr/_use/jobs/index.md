---
layout: default
title: Jobs
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: cb77eb500e01b9b74f09797e0a0f0908211abafd
---

# Jobs
{: .no_toc }

Suivre, arrêter, relancer, approuver et supprimer les jobs que lancent vos formulaires
{: .fs-6 .fw-300 }

---

Pour tous ceux qui lancent des formulaires : ce qu'est un job, où le trouver, et qui peut le voir.

---

## Qu'est-ce qu'un job

Un job est une exécution d'un formulaire : AnsibleForms l'enregistre avec son statut, ses extravars et sa sortie dès que le formulaire est soumis. Chaque job conserve :

* le **formulaire** qu'il a exécuté et l'**utilisateur** qui l'a lancé (avec le type d'utilisateur, comme `local` ou `ldap`) ;
* son **type de job** et son **statut**, ainsi que son **heure de début** et son **heure de fin** ;
* sa **sortie**, les extravars et les identifiants avec lesquels il s'est exécuté, et les valeurs de champ saisies dans le formulaire.

Un formulaire multistep crée un job pour le formulaire et un job par étape. Les étapes sont liées au job principal et listées sous lui.

Les mêmes jobs peuvent être lancés, suivis et gérés via l'[API REST](../api/jobs.html).

---

## La page Jobs

Le lien **Jobs** de l'en-tête ouvre la liste de tous les jobs, du plus récent au plus ancien (`/jobs/all`). La page et son lien sont affichés aux utilisateurs dont le rôle définit l'[option de rôle](../repositories/roles.html#role-options) `showJobs`.

![La liste des jobs](../assets/screenshots/job-log.jpg)

Le menu de gauche classe les jobs dans le temps, avec le nombre de jobs de chaque entrée ; une entrée de statut filtre la liste sur ce statut :

| Section | Entrée du menu | Affiche |
|---|---|---|
| **Passé** | **Réussi** | Les jobs au statut `success` |
| | **Échoué** | Les jobs au statut `failed` |
| | **Annulé** | Les jobs au statut `aborted` |
| | **Rejeté** | Les jobs au statut `rejected` |
| | **Abandonné** | Les jobs au statut `abandoned` |
| **Présent** | **En cours** | Les jobs au statut `running` |
| | **En pause** | Les jobs au statut `paused`, depuis la 7.10.0 (voir [Mettre des jobs en pause](pausing.html)) |
| | **En attente d'approbation** | Les jobs au statut `approve` ; le compteur passe à l'orange quand un job attend |
| **Futur** | **Planifiés** | La page [Planifications](schedules.html) (option de rôle `allowScheduledJobs`) |
| | **Enregistrés** | La page [Jobs enregistrés](stored-jobs.html) (option de rôle `allowStoredJobs`) |
| | **Système** | La page [Tâches système](system-tasks.html), depuis la 7.8.0 (option de rôle `showSettings`, admins) |

Le menu n'a pas d'entrée pour tous les jobs : le lien **Jobs** de l'en-tête les affiche tous, jobs `warning` compris.

Au-dessus du tableau, sur la ligne de titre :

* la **zone de recherche** garde les jobs dont les colonnes affichées contiennent le texte (sans tenir compte de la casse), ou dont l'une des étapes l'a comme id ou comme cible ;
* **Supprimer** (avec le nombre de jobs cochés) supprime ensemble les jobs cochés dans la première colonne ;
* **Colonnes** affiche ou masque les colonnes `id`, `form`, `job type`, `status`, `start time`, `end time`, `duration` et `user` ; la durée d'un job en cours s'incrémente ;
* **Actualiser** recharge la liste.

La liste charge les jobs les plus récents, autant que l'indique le réglage [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (**Paramètres > Système > Général**, onglet **Jobs**, `1000` par défaut) ; ses pages, sa recherche et ses filtres portent sur ces jobs.

Chaque colonne peut être triée et a son propre champ de filtre. Un job multistep a une flèche juste avant son `form` qui déplie ses étapes ; un clic sur le reste d'une ligne ouvre le job.

---

## La cloche

Depuis la 7.12.0, la cloche de l'en-tête rassemble ce qui vous attend, avec un compteur rouge du total.

Un clic ouvre toujours son menu, qui ne liste que les lignes où quelque chose attend, chacune avec un compteur orange, dans cet ordre :

| Ligne | Compte | Affichée pour | Un clic ouvre |
|---|---|---|---|
| **Jobs en pause** | Les jobs en pause que vous voyez sous **En pause** : tous pour un administrateur ou un rôle avec `showAllJobLogs` ou `manageAllJobs`, sinon les vôtres. Un job multistep compte une fois, pas ses étapes | Les utilisateurs qui voient la page Jobs | **Jobs > En pause** |
| **Jobs en attente d'approbation** | Les jobs en attente d'une approbation qu'un de vos rôles peut donner, tous pour un administrateur | Les utilisateurs qui voient la page Jobs | **Jobs > En attente d'approbation** |
| **Runners en attente d'approbation** | Les [runners qui ont demandé à rejoindre l'instance](../runners/list.html#approving-a-runner) | Les rôles avec `showSettings` ou `showConnectionsSettings` | **Connexions > Runners** |
| **Builders en attente d'approbation** | Les [builders qui ont demandé à rejoindre l'instance](../rte/builder.html#joining-the-controller) | Les mêmes | **Connexions > Builders** |
| **Dépôts dont le pull a échoué** | Les [dépôts](../repositories/adding.html#the-repositories-page) dont le dernier pull a échoué | Les mêmes | **Connexions > Dépôts** |
| **Dépôts dont le push a échoué** | Les dépôts dont le dernier push a échoué | Les mêmes | **Connexions > Dépôts** |

Le libellé d'une ligne suit son compteur : **Job en pause** pour un, **Jobs en pause** pour plusieurs, et ainsi de suite pour chaque ligne.

Une ligne quitte le menu d'elle-même dès que sa cause est traitée : le job repris ou interrompu, le job, le runner ou le builder approuvé ou rejeté, le pull ou le push suivant réussi. Les compteurs suivent en direct, sans recharger la page.

Quand rien n'attend, la cloche n'affiche aucun compteur, et son menu montre une seule ligne grise avec une coche, **Rien en attente**.

Jusqu'à la 7.11, la cloche ne comptait que les jobs et les runners en attente d'approbation, et ouvrait leur liste quand un seul des deux attendait.

---

## Qui voit quels jobs

Les jobs qu'un utilisateur voit dépendent de ses rôles :

| Utilisateur | Voit |
|---|---|
| Admin (rôle `admin`) | Tous les jobs |
| Option de rôle `showAllJobLogs` | Tous les jobs |
| Option de rôle `manageAllJobs` (depuis la 7.3.0) | Tous les jobs, et peut les arrêter, les supprimer et les relancer |
| Tout autre utilisateur | Ses propres jobs, et les jobs en attente d'une approbation qui nomme l'un de ses rôles |

Jusqu'à la 7.2, tout utilisateur pouvait ouvrir n'importe quel job en attente d'approbation, extravars et sortie comprises ; depuis la 7.3.0, seuls son propriétaire et ses approbateurs le peuvent. Voir un job ne donne pas droit à toutes les actions sur lui : arrêter, supprimer et relancer le job d'un autre utilisateur demande d'être admin ou d'avoir `manageAllJobs`, et `showAllJobLogs` ne fait qu'afficher les jobs. Supprimer demande aussi `allowJobDeletion`, et relancer `allowJobRelaunch`.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Statuts et types](statuses.html) | Chaque statut qu'un job peut avoir, et les types de job |
| [Suivre un job](following.html) | Sortie en direct, extravars, filtres et téléchargements |
| [Actions sur les jobs](actions.html) | Lancer, arrêter, relancer, approuver ou rejeter, et supprimer un job |
| [Mettre des jobs en pause](pausing.html) | Arrêter un job en cours entre deux étapes, et le laisser reprendre plus tard |
| [Planifications](schedules.html) | Exécuter un formulaire plus tard, selon un cron ou une rrule, et gérer toutes les planifications |
| [Jobs enregistrés](stored-jobs.html) | Conserver les données d'un formulaire pour les recharger plus tard |
| [Nettoyage](cleanup.html) | Les jobs interrompus par un redémarrage, et la durée de conservation des jobs terminés |
| [Tâches système](system-tasks.html) | Les tâches de maintenance qu'AnsibleForms exécute seul, et quand elles s'exécutent |
