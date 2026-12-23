---
layout: default
title: "La page des planifications"
parent: "Planifications"
nav_order: 2
translated_from: d70617aa49be61ec3f27e6c22414ae83d41da6dd
---

# La page des planifications
{: .no_toc }

Toutes les planifications dans une seule liste, et la page de chacune
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les utilisateurs avec `allowScheduledJobs` : trouver, modifier, exécuter et désactiver les planifications.

---

## La liste des planifications

**Jobs > Planifiés** liste toutes les planifications et nécessite `allowScheduledJobs` ; une ligne ouvre la page de la planification.

| Colonne | Affiche |
|---|---|
| **Activé** | Si la planification s'exécute selon sa propre planification |
| **Nom** et **Formulaire** | La planification, et le formulaire qu'elle exécute |
| **Planification** | Sa planification en langage courant, comme *At 02:00 AM* ; survolez-la pour voir le cron ou la règle elle-même |
| **Dernière exécution** | Quand elle s'est exécutée pour la dernière fois |
| **Prochaine exécution** | Quand elle s'exécute la prochaine fois, un tiret quand elle n'a aucune exécution à venir |
| **Statut** | Son dernier lancement : s'il a démarré un job, ou **Démarrage…** pendant qu'elle en lance un |

La colonne **Planification** indique une planification unique par **Exécution unique**. Une rrule que le langage courant ne peut pas décrire est affichée telle quelle. Le menu de chaque ligne propose :

| Action | Ce qu'elle fait |
|---|---|
| **Modifier** | Ouvre la page de la planification |
| **Exécuter maintenant** | Exécute la planification maintenant, sans attendre sa planification |
| **Activer** ou **Désactiver** | Active ou désactive la planification, selon le cas, comme l'indique sa colonne **Activé** |
| **Supprimer** | Supprime la planification ; elle cesse immédiatement de s'exécuter |

**Nouvelle planification** en crée une de zéro, en trois étapes : **Détails** (son **Nom**, sa **Description** et son **Formulaire**), **Planification** (sa planification et sa fin) et **Variables supplémentaires**. **Variables supplémentaires** est du YAML sans formulaire pour le remplir : ajoutez donc vous-même les valeurs dont le playbook a besoin, sous forme de dictionnaire (paires clé: valeur).

---

## La page d'une planification

La page d'une planification reprend les étapes de son dialogue en onglets, avec **Exécuter maintenant**, **Supprimer** et **Enregistrer** en haut à droite.

| Onglet | Ce qu'il contient |
|---|---|
| **Détails** | **Nom**, **Description**, **Formulaire**, puis **Dernier lancement**, **Job lancé**, **Dernière exécution**, **Prochaine exécution** et **Activé** |
| **Planification** | Comment elle est planifiée (voir [Quand une planification s'exécute](timing.html#timing-a-schedule)) et comment elle se termine (voir [La fin d'une planification](timing.html#the-end-of-a-schedule)) |
| **Variables supplémentaires** | Le YAML que reçoit le job ; pour une planification conservée dans git, aussi les invites de son fichier |
| **Exécutions** | Les jobs qu'elle a démarrés, le plus récent en premier ; une ligne ouvre le job |

**Dernier lancement** indique comment s'est passé son dernier lancement, sous forme de statut : un échec en donne la raison au survol. **Job lancé** pointe vers le job qu'elle a démarré, pour que vous puissiez l'ouvrir et voir comment il s'est terminé. L'onglet **Exécutions** liste les jobs que vous pouvez voir, avec l'utilisateur sous lequel ils ont tourné, leur début, leur fin, leur durée et leur statut ; leur nombre figure dans le titre de l'onglet.

L'interrupteur **Activé** met une planification en pause sans la supprimer, et est enregistré avec **Enregistrer**, comme chaque champ de la page. Une planification désactivée reste listée avec ses réglages, mais ne s'exécute pas d'elle-même : une planification récurrente saute ses exécutions, et une planification unique attend au-delà de son moment jusqu'à ce qu'elle soit réactivée. **Exécuter maintenant** l'exécute toujours à la demande. Une nouvelle planification est activée.
