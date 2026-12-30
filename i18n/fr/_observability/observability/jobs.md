---
layout: default
title: "Jobs"
nav_order: 3
translated_from: 0fb57a26d7ef6369f15e9ec3c8cefdf15a26e3cf
---

# Jobs
{: .no_toc }

Les jobs planifiés, en cours et en attente en ce moment, et ceux qui se sont terminés dans une période
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les cartes

Depuis la 7.14.0, cette page montre les jobs de la [période](./#the-period) choisie à côté du titre, aujourd'hui à l'ouverture. En 7.13, ils étaient sur la page [Résumé](summary.html). Chaque carte a un nombre et ouvre son onglet :

| Carte | Ce qu'elle compte |
|---|---|
| **Jobs prévus aujourd'hui** | Les exécutions planifiées encore à venir aujourd'hui, une pour chaque exécution ; seulement pour les utilisateurs qui peuvent voir les planifications |
| **Jobs en cours** | Les jobs en cours en ce moment |
| **Jobs en pause** | Les jobs en pause en ce moment |
| **Jobs à approuver** | Les jobs qui attendent une approbation en ce moment |
| **Jobs réussis aujourd'hui** | Les jobs qui ont réussi ; **Jobs réussis** pour une période plus longue |
| **Jobs échoués aujourd'hui** | Les jobs qui ont échoué ; **Jobs en échec** pour une période plus longue |

Les quatre premières concernent le moment présent, elles sont donc grisées pour **La semaine dernière** et **Le mois dernier**. Un job terminé avec un avertissement n'est dans aucune des deux dernières : le [Résumé](summary.html) le compte dans ce qui demande votre attention.

---

## Les tableaux

La page s'ouvre sur le premier onglet qui contient quelque chose. Un clic sur une ligne ouvre le job, ou la planification d'une exécution planifiée. La recherche porte sur tous les onglets à la fois, et chaque onglet compte alors les lignes qu'elle trouve.

Un tableau affiche autant de lignes qu'il en tient dans la fenêtre, les jobs les plus récents en premier. Tous les jobs, avec leurs filtres et leurs actions, sont sous [**Jobs**](../jobs/) dans l'en-tête. La page s'actualise toutes les 30 secondes, et aussitôt qu'un job change ; une période terminée est lue une seule fois.
