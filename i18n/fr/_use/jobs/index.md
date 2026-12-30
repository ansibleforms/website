---
layout: default
title: "Jobs"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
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
* son [**type de job**](types.html) et son [**statut**](statuses.html), ainsi que son **heure de début** et son **heure de fin** ;
* sa **sortie**, les extravars et les identifiants avec lesquels il s'est exécuté, et les valeurs de champ saisies dans le formulaire.

Un formulaire multistep crée un job pour le formulaire et un job par étape. Les étapes sont liées au job principal et listées sous lui.

Les mêmes jobs peuvent être lancés, suivis et gérés via l'[API REST](../api/jobs.html).

---

## La page Jobs

Le lien **Jobs** de l'en-tête ouvre la liste de tous les jobs, du plus récent au plus ancien (`/jobs/all`). La page et son lien sont affichés aux utilisateurs dont le rôle définit l'[option de rôle](../repositories/role-options.html) `showJobs`.

![La liste des jobs](../assets/screenshots/job-log.jpg)

Le menu de gauche classe les jobs dans le temps, avec le nombre de jobs de chaque entrée ; une entrée de statut filtre la liste sur ce statut :

| Section | Entrée du menu | Affiche |
|---|---|---|
| **Passé** | **Réussi** | Les jobs au statut `success` |
|  | **Requiert une attention** | Les jobs au statut `warning`, depuis la 7.8.0 (voir [Un job qui requiert une attention](statuses.html#a-job-that-needs-attention)) |
| | **Échoué** | Les jobs au statut `failed` |
| | **Annulé** | Les jobs au statut `aborted` |
| | **Rejeté** | Les jobs au statut `rejected` |
| | **Abandonné** | Les jobs au statut `abandoned` |
| **Présent** | **En cours** | Les jobs au statut `running` |
| | **En pause** | Les jobs au statut `paused`, depuis la 7.10.0 (voir [Mettre des jobs en pause](pausing.html)) |
|  | **En attente d'approbation** | Les jobs au statut `approve` |
| **Futur** | **Planifiés** | La page [Planifications](schedules.html) (option de rôle `allowScheduledJobs`) |
| | **Enregistrés** | La page [Jobs enregistrés](stored-jobs.html) (option de rôle `allowStoredJobs`) |
| | **Système** | La page [Tâches système](system-tasks.html), depuis la 7.8.0 (option de rôle `showSettings`, admins) |

Le compteur d'une entrée de **Présent** devient orange tant qu'elle contient un job. Le menu n'a pas d'entrée pour tous les jobs : le lien **Jobs** de l'en-tête les affiche tous.

Au-dessus du tableau, sur la ligne de titre :

* la **zone de recherche** garde les jobs dont les colonnes affichées contiennent le texte (sans tenir compte de la casse), ou dont l'une des étapes l'a comme id ou comme cible ;
* **Tout sélectionner** coche tous les jobs de la liste que vous pouvez supprimer, et ceux en pause que vous pouvez reprendre ou interrompre, sur toutes les pages, en tenant compte de la recherche et des filtres, et **Effacer la sélection** les décoche ;
* **Supprimer** (avec le nombre de jobs cochés) supprime ensemble les jobs cochés dans la première colonne ;
* **Reprendre** et **Interrompre**, depuis la 7.10.0, agissent sur les jobs en pause parmi ceux qui sont cochés ;
* **Colonnes** affiche ou masque les colonnes **ID**, **Formulaire**, **Type de job**, **Heure de début**, **Heure de fin**, **Durée**, **Statut** et **Lancé par** ; la durée d'un job en cours augmente en direct ;
* **Actualiser** recharge la liste.

Depuis la 7.14.0, la liste contient tous les jobs conservés, lus sur le serveur une page à la fois : sa recherche, ses filtres et son ordre portent sur tous, pas seulement sur la page affichée. Le menu compte tous les jobs que vous pouvez voir, quels que soient la recherche et les filtres. Jusqu'à la 7.13, la liste, sa recherche et les compteurs du menu ne portaient que sur les jobs les plus récents, `1000` sauf si `JOBS_LIST_SIZE` en disait autrement.

Un clic sur l'en-tête d'une colonne trie selon elle. Depuis la 7.14.0, il ouvre plutôt un menu sous l'en-tête, qui trie la liste dans les deux sens et la filtre selon cette colonne :

* **texte** : une zone de recherche et une case à cocher pour chaque valeur que laissent la recherche et les autres filtres, avec **Tout sélectionner** ;
* **nombres** : de et à, une durée en minutes ;
* **dates** : de et à, chacune choisie dans un calendrier.

Un entonnoir bleu dans l'en-tête signale une colonne filtrée, et **Effacer le filtre** dans son menu retire le filtre. Les filtres de plusieurs colonnes se cumulent. Les listes des paramètres et des pages d'enregistrement ont les mêmes menus, tout comme le [journal d'audit](../observability/audit-log.html).

Un job multi-étapes a une flèche juste avant son formulaire qui déplie ses étapes ; un clic sur le reste d'une ligne ouvre le job, ou sa revue quand il attend votre approbation.

---

## La cloche

La cloche de l'en-tête, et ce qu'elle compte, est décrite dans [Dans l'application](../notifications/in-the-app.html#the-bell).

---

## Qui voit quels jobs

Les jobs qu'un utilisateur voit dépendent de ses rôles :

| Utilisateur | Voit |
|---|---|
| Admin (rôle `admin`) | Tous les jobs |
| Option de rôle `showAllJobLogs` | Tous les jobs |
| Option de rôle `manageAllJobs` (depuis la 7.3.0) | Tous les jobs, et peut les arrêter, les supprimer et les relancer ; depuis la 7.14.0, pas arrêter ceux d'un formulaire avec `abortable: false` |
| Tout autre utilisateur | Leurs propres jobs, et les jobs en attente d'une approbation qu'ils peuvent donner : par leur rôle et, depuis la 7.12.0, par groupe, par utilisateur ou en tant que [délégué](../profile/approvals/delegating.html) |

Jusqu'à la 7.2, tout utilisateur pouvait ouvrir n'importe quel job en attente d'approbation, extravars et sortie comprises ; depuis la 7.3.0, seuls son propriétaire et ses approbateurs le peuvent. Voir un job ne donne pas droit à toutes les actions sur lui : arrêter, supprimer et relancer le job d'un autre utilisateur demande d'être admin ou d'avoir `manageAllJobs`, et `showAllJobLogs` ne fait qu'afficher les jobs. Depuis la 7.14.0, seul un admin arrête les jobs d'un formulaire avec `abortable: false`. Supprimer demande aussi `allowJobDeletion`, et relancer `allowJobRelaunch`.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Statuts de job](statuses.html) | Tous les statuts qu'un job peut avoir, et ce que vous pouvez faire d'un job dans chacun d'eux |
| [Types de job](types.html) | Les genres de job, et ce que chacun exécute |
| [Suivre un job](following.html) | Sortie en direct, extravars, filtres et téléchargements |
| [Actions sur les jobs](actions.html) | Lancer, arrêter, relancer, approuver ou rejeter, et supprimer un job |
| [Mettre des jobs en pause](pausing.html) | Arrêter un job en cours entre deux étapes, et le laisser reprendre plus tard |

Pages associées :

| Page | Contenu |
|---|---|
| [Planifications](schedules.html) | Exécuter un formulaire plus tard, selon un cron ou une rrule, et gérer toutes les planifications |
| [Jobs enregistrés](stored-jobs.html) | Conserver les données d'un formulaire pour les recharger plus tard |
| [Nettoyage](cleanup.html) | Les jobs interrompus par un redémarrage, et la durée de conservation des jobs terminés |
| [Tâches système](system-tasks.html) | Les tâches de maintenance qu'AnsibleForms exécute seul, et quand elles s'exécutent |
