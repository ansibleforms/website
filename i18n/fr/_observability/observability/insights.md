---
layout: default
title: "Analyses"
nav_order: 6
translated_from: e6160dacfb4bb80df04dd31af390c4d1b1b779ed
---

# Analyses
{: .no_toc }

Le bilan des derniers jours : les exécutions, les changements, les échecs et les approbations
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Depuis la 7.14.0, les pages Analyses font le total des jobs d'une période. La [période, le graphique et le tableau](./#the-period) fonctionnent de la même façon sur toutes.

---

## Exécutions de formulaires

Combien de fois chaque formulaire s'exécute, combien d'exécutions réussissent et combien de temps elles prennent. Une exécution est un job qui s'est terminé ; les étapes d'un formulaire multi-étapes ou d'un workflow ne comptent pas séparément :

| Carte | Ce qu'elle montre |
|---|---|
| **Exécutions** | Les jobs qui se sont terminés, quelle qu'en soit la façon |
| **Taux de réussite** | La part qui a réussi, parmi ceux qui ont réussi ou échoué. Un job terminé avec un avertissement compte comme réussi |
| **Exécutions en échec** | Les jobs qui ont échoué |
| **Durée moyenne** | Le temps qu'ont pris les exécutions réussies, sans le temps passé en pause |
| **Attente moyenne** | Le temps que les jobs ont attendu un runner |

Le graphique montre les exécutions selon la façon dont elles se sont terminées : réussies, échouées, interrompues, rejetées ou abandonnées. Le tableau a une ligne par formulaire, avec les mêmes chiffres, son exécution la plus longue, combien d'utilisateurs l'ont exécuté, qui l'a exécuté le plus et sa dernière exécution.

La page couvre tous les jobs encore conservés, y compris ceux d'avant la 7.14.0. Seule l'attente n'est enregistrée que depuis la 7.14.0.

---

## Changements des hôtes

Ce que les jobs ont modifié sur chaque hôte. Les cartes comptent les changements, ainsi que les hôtes, les jobs et les formulaires dont ils viennent. Un changement est une tâche qu'Ansible signale comme modifiée, et un job en [mode check](../jobs/actions.html#check-mode) n'en a aucun.

Le tableau a une ligne par job et par hôte : les tâches qui ont modifié quelque chose, le formulaire, qui l'a lancé et qui l'a approuvé. Le chevron d'une ligne liste ses tâches une par une, et le numéro du job ouvre le job. La page couvre tous les jobs encore conservés.

---

## Échecs des hôtes

Ce qui a échoué sur chaque hôte, et pourquoi. Les cartes comptent les échecs, ainsi que les hôtes, les jobs et les formulaires dont ils viennent. Le graphique distingue les tâches échouées des hôtes qui étaient **Injoignable**.

Le tableau est celui de **Changements des hôtes**, avec l'erreur de chaque tâche au lieu des approbateurs. Ce qu'un playbook ignore ou rattrape n'est pas un échec, et un job qui a échoué avant d'atteindre un hôte n'est pas ici : trouvez-le sur la page [Jobs](jobs.html). La page couvre tous les jobs encore conservés.

---

## Approbations

Comment chaque [approbation](../forms/approval.html) s'est terminée. Une approbation à plusieurs étapes compte une fois par étape :

| Carte | Ce qu'elle montre |
|---|---|
| **Approuvé** | Les approbations que quelqu'un a approuvées |
| **Rejeté** | Celles que quelqu'un a rejetées |
| **Expiré** | Celles que personne n'a décidées à temps, que le job ait ensuite continué ou ait été rejeté |
| **Attente moyenne** | Le temps que les jobs ont attendu la décision |

Le tableau a une ligne pour chacune : le formulaire, l'approbation, qui l'a décidée et au nom de qui, combien de temps le job a attendu, le résultat et le commentaire. Le numéro du job ouvre le job.

L'historique commence avec la 7.14.0 et est conservé 90 jours. La mise à niveau le remplit avec les votes des 90 jours précédents, sans le temps que les jobs ont attendu ni les approbations qui ont expiré.
