---
layout: default
title: "Cadencement et fin"
parent: "Planifications"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Cadencement et fin
{: .no_toc }

Selon un cron, selon une règle de récurrence ou une seule fois, et quand elle s'arrête
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les utilisateurs avec `allowScheduledJobs` : quand une planification s'exécute, et quand elle prend fin.

---

## Quand une planification s'exécute

Une planification s'exécute de l'une de trois façons, choisie sous **Type de planification** dans son onglet **Planification** ; la rrule est nouvelle dans la 7.8.0.

| Planification | S'exécute | Voir |
|---|---|---|
| **Cron** | De façon récurrente, selon une expression cron dans le fuseau horaire du serveur | [Expressions cron et fuseau horaire](#cron-expressions-and-time-zone) |
| **Règle de récurrence (rrule)** | De façon récurrente, selon une règle iCal dans son propre fuseau horaire | [Règles de récurrence](#recurrence-rules) |
| **Exécution unique** | Une fois, à une date et une heure | [Comment s'exécute une planification](running.html#how-a-schedule-runs) |

Avec un cron ou une rrule, l'éditeur affiche les trois prochaines exécutions, et les arrête à la fin de la planification. Changer de planification ne garde que celle choisie : une planification passée d'un cron à une rrule perd son cron.

---

## Expressions cron et fuseau horaire

Une planification récurrente peut prendre une expression cron standard à 5 champs : minute, heure, jour du mois, mois et jour de la semaine.

| Expression | S'exécute |
|---|---|
| `*/15 * * * *` | Toutes les 15 minutes |
| `0 2 * * *` | Tous les jours à 02:00 |
| `30 7 * * 1-5` | Du lundi au vendredi à 07:30 |
| `0 0 1 * *` | À minuit le premier jour de chaque mois |

L'éditeur cron décrit l'expression en mots, propose des préréglages et affiche un aperçu des prochaines exécutions. Le serveur refuse une expression qu'il ne peut pas exécuter, ou qui ne peut jamais se produire. D'autres exemples, et les fonctionnalités cron que l'éditeur n'accepte pas, se trouvent dans la FAQ sous [Quelles expressions cron puis-je utiliser ?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Les planifications cron s'exécutent dans le fuseau horaire du serveur, défini avec [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (par défaut `UTC`), et non dans le fuseau horaire de votre profil ou de votre navigateur. L'éditeur cron affiche l'aperçu des prochaines exécutions dans ce même fuseau.

---

## Règles de récurrence

Depuis la 7.8.0, une planification récurrente peut prendre à la place une règle de récurrence iCal (rrule), qui s'exécute dans son propre fuseau horaire.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

La première s'exécute chaque jour à 02:00 à Bruxelles, la deuxième chaque lundi à 06:00 UTC, la troisième le dernier jour ouvré de chaque mois à 07:30 à New York. Une règle tient sur une ligne, ses parties séparées par des espaces :

| Partie | Ce qu'elle indique |
|---|---|
| `DTSTART` | La première exécution, avec un `TZID` (une zone IANA comme `Europe/Brussels`, ou un décalage comme `UTC+5` ou `GMT-3`), ou en UTC terminée par `Z` |
| `RRULE` | Quand elle se répète : `FREQ` avec un `INTERVAL` d'au moins 1, et `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … selon les besoins ; une ou plusieurs |
| `EXRULE` | Facultatif : une règle d'exécutions à sauter |

Le serveur refuse une règle qu'il ne peut pas exécuter, et dit pourquoi :

- aucun `DTSTART`, plus d'un, ou un sans fuseau horaire, et `EXDATE` ou `RDATE` ;
- une règle sans `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` avec un nombre (`5MO`), ou `COUNT` avec `UNTIL` ;
- `COUNT` au-delà de 999, un nombre `BYxxx` hors de sa plage (`BYHOUR` de 0 à 23, `BYSETPOS` de 1 à 366 ou de -366 à -1 …), un `WKST` qui n'est pas un jour de la semaine, un `DTSTART` ou un `UNTIL` qui n'est pas une vraie date (`20300230`), ou une partie donnée deux fois dans une règle ;
- une règle qui ne se déclenche jamais : aucune exécution dans les 50 ans qui suivent son `DTSTART`, comme `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` à partir de minuit, qui ne tombe que sur les heures paires.

L'éditeur est une zone de texte : une nouvelle rrule commence chaque jour à minuit dans le fuseau horaire de votre navigateur. Il dit aussitôt pourquoi une règle serait refusée, sinon affiche ses trois prochaines exécutions dans le fuseau propre à la règle, ou **Cette rrule n'a plus d'exécution à venir.** quand son `UNTIL` ou son `COUNT` est dépassé. Une heure qu'un passage à l'heure d'été saute s'exécute quand l'horloge l'atteint (02:30 s'exécute à 03:30 la nuit où l'horloge passe de 02:00 à 03:00), comme le fait un cron ; une heure que l'horloge affiche deux fois s'exécute une fois, à la première.

---

## La fin d'une planification

Depuis la 7.8.0, une planification par cron ou par rrule peut prendre fin ; sous **Fin** dans son onglet **Planification**, choisissez une option.

| Fin | La planification se termine |
|---|---|
| **Jamais** | Jamais : la valeur par défaut, et celle de chaque planification d'avant la 7.8.0 |
| **À une date** | À la date et à l'heure choisies : aucune exécution après |
| **Après** … **exécutions** | Une fois qu'elle a démarré autant de jobs au total, ceux que liste son onglet **Exécutions** ; le champ indique combien jusqu'ici |

**À la fin**, elle est désactivée (**La désactiver**, la valeur par défaut) ou supprimée (**La supprimer**). La tâche système **Terminer les planifications échues** applique les fins chaque minute, et une planification qui atteint son nombre d'exécutions se termine juste après la dernière. Le `UNTIL` ou le `COUNT` propre à une rrule s'applique toujours ; la fin s'y ajoute.

Une planification unique n'a pas de fin : elle se termine avec son exécution. Son interrupteur **Supprimer après exécution**, activé par défaut, la supprime après son exécution ; désactivé, la planification est désactivée après son exécution et conservée avec son résultat.
