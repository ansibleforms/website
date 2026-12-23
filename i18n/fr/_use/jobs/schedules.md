---
layout: default
title: "Planifications"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Planifications
{: .no_toc }

Exécuter un formulaire plus tard, selon un cron ou une rrule, et gérer toutes les planifications
{: .fs-6 .fw-300 }

---

Pour tous ceux qui veulent qu'un formulaire s'exécute en leur absence : ce qu'est une planification, et qui peut en créer une.

---

## Ce qu'est une planification

Une planification exécute un formulaire toute seule, avec les valeurs avec lesquelles elle a été créée : une fois à une heure fixée, ou de façon répétée. Chaque exécution est un [job](./) ordinaire, avec son propre statut et sa propre sortie.

Vous en créez une depuis un formulaire, avec la flèche à côté de **Soumettre**, ou sous **Jobs > Planifiés**. Ce que vous pouvez faire dépend de vos [options de rôle](../repositories/role-options.html) :

| Option de rôle | Ce qu'elle permet |
|---|---|
| `allowPlannedJobs` | **Exécuter plus tard** : planifier une exécution d'un formulaire pour vous-même, une seule fois |
| `allowScheduledJobs` | Créer, voir et modifier toutes les planifications, uniques et récurrentes : une option de niveau admin (voir [l'avertissement](schedules/creating.html#the-form-actions)) |

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Planifier un formulaire](schedules/creating.html) | Exécuter un formulaire plus tard, ou de façon répétée, depuis le formulaire lui-même |
| [La page des planifications](schedules/list.html) | Toutes les planifications dans une seule liste, et la page de chacune |
| [Cadencement et fin](schedules/timing.html) | Selon un cron, selon une règle de récurrence ou une seule fois, et quand elle s'arrête |
| [Comment s'exécute une planification](schedules/running.html) | La file d'attente, l'utilisateur au nom duquel tourne une exécution, et le job qu'elle crée |
| [Exécutions planifiées](schedules/planned-runs.html) | Ce que fait Exécuter plus tard : une exécution d'un formulaire, au nom de l'utilisateur qui l'a planifiée |
| [Dans git et l'API](schedules/as-code.html) | Les planifications conservées dans un dépôt git, et leurs champs dans l'API |
