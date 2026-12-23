---
layout: default
title: "Dans git et l'API"
parent: "Planifications"
nav_order: 6
translated_from: e5570bd2d39422473ba1f7c027d3eb95b87f3457
---

# Dans git et l'API
{: .no_toc }

Les planifications conservées dans un dépôt git, et leurs champs dans l'API
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs et les scripts : les planifications depuis l'extérieur de l'application.

---

## Planifications dans un dépôt git

Depuis la 7.8.0, les planifications peuvent aussi être conservées dans un dépôt git, comme entrées d'une liste `controller_schedules:` dans ses fichiers YAML. Un dépôt au plus a l'usage **Planifications** : ses entrées sont lues dans **Jobs > Planifiés** à chaque pull, planifiées par un `cron`, une `rrule` ou un `one_time_run`, et une planification créée ou modifiée dans l'application est réécrite dans son fichier, en attente du push du dépôt. Sa fin ne fait jamais que désactiver une telle planification, et la supprimer dans l'application retire aussi son entrée du fichier. Voir [Dépôts git](../../repositories/).

---

## Dans l'API

Depuis la 7.8.0, une planification de l'API a trois champs de planification, dont exactement un est défini : `cron`, `rrule` ou `one_time_run`.

| Champ | Contient |
|---|---|
| `cron` | Une expression cron |
| `rrule` | Une règle de récurrence, sur une ligne |
| `one_time_run` | Le moment de son unique exécution, une heure ISO 8601 avec son décalage ou `Z` (`2026-11-15T22:00:00+01:00`) |
| `ends`, `end_at`, `end_count`, `end_action` | Sa fin : `never`, `date` ou `count`, sa date, son nombre d'exécutions, et `disable` ou `remove` |
| `remove_after_run` | Une planification unique : `false` la conserve, désactivée, après son exécution |

{: .warning }
> La paire que l'API acceptait avant la 7.8.0, `one_time_run: true` avec `run_at`, est obsolète depuis la 7.8.0 et supprimée dans la 8. Elle est toujours lue comme `one_time_run` à ce moment-là, avec un avertissement dans le journal du serveur ; `one_time_run: false` avec un cron est lu comme ce cron.
