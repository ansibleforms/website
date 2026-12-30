---
layout: default
title: "Journalisation"
parent: "Variables d'environnement"
nav_order: 7
translated_from: dda83db4e85c4ea13b4edf1283284346b821aa0a
---

# Journalisation
{: .no_toc }

Niveaux de journalisation, fichiers, syslog et couleurs de la console
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modifiez-les pour régler la quantité de journalisation, l'emplacement des fichiers de journaux, ou afficher les horodatages dans votre propre fuseau horaire.

---

## Exemple

Journaliser davantage, dans les fichiers et sur la console, et écrire les horodatages du journal à l'heure d'Amsterdam. Dans le `.env` du projet compose :

```bash
LOG_LEVEL=info
LOG_TZ=Europe/Amsterdam
```

Depuis la 7.14.0, la console suit `LOG_LEVEL`, comme les fichiers. Jusqu'à la 7.13, elle avait son propre niveau, `LOG_CONSOLE_LEVEL`, qui n'est plus lu.

---

## Syslog

Les serveurs syslog ne se configurent plus ici : ajoutez-les dans **Paramètres > Connexions > Syslog**, voir [Journaux](../production/logs.html#syslog). Les variables `LOG_SYSLOG_*` ci-dessous sont obsolètes depuis la 7. Le premier démarrage qui trouve `LOG_SYSLOG_HOST` défini les importe une fois comme serveur syslog `syslog`, qui reçoit le journal du serveur, puis les ignore par la suite.

---

## Variables

Toutes les variables de ce groupe, avec leur type, leur valeur par défaut et leur description :

{% include env_vars_table.html group="logging" %}
