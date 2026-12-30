---
layout: default
title: "Résumé"
nav_order: 2
translated_from: bd6ae0aba9aeaba5df4db0ea032d76cb6611c9f4
---

# Résumé
{: .no_toc }

Ce qui demande votre attention, les jobs d'une période et le système en un coup d'œil
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce qui demande votre attention

Ces lignes s'affichent en haut de la page, seulement quand il y a quelque chose à regarder. Un clic sur l'une d'elles ouvre sa page, et le × les ferme jusqu'à ce que vous ouvriez de nouveau la page :

| Ligne | S'affiche quand |
|---|---|
| **Jobs terminés aujourd'hui qui requièrent une attention** | Un job de la période s'est terminé avec un avertissement |
| **Runners en attente d'approbation** | Un runner ou un builder a demandé à rejoindre |
| **Non connectés** | Un runner ou un builder activé n'est pas connecté |
| **Dépôt dont le pull a échoué** | Le dernier pull d'un dépôt a échoué |
| **Dépôt dont le push a échoué** | Le dernier push d'un dépôt a échoué |
| **Disque presque plein** | Le disque du dossier de données est plein à 85 % ou plus |
| **Vérifications avec avertissement** | Une vérification de la page [Statut](status.html) est orange ; une rouge a sa propre ligne |

---

## Les jobs

Depuis la 7.14.0, la page montre la [période](./#the-period) choisie à côté du titre, aujourd'hui à l'ouverture. Ses cartes comptent les jobs planifiés, en cours, en pause et en attente d'approbation en ce moment, et ceux qui ont réussi et échoué dans la période. Un clic sur une carte ouvre son onglet sur la page [Jobs](jobs.html). En 7.13, la page listait elle-même les jobs du jour.

Sous les cartes se trouvent les exécutions de la période, dans un graphique selon la façon dont elles se sont terminées, avec leur nombre, le taux de réussite et celles en échec. Un clic sur un jour du graphique n'affiche que ce jour, aussi dans les cartes et les derniers échecs. Le titre mène à [Exécutions de formulaires](insights.html#form-runs), pour la même période.

---

## Le système

Quatre cartes montrent comment va l'instance en ce moment, quelle que soit la période. Chacune ouvre sa page :

| Carte | Ce qu'elle montre |
|---|---|
| **Runners** | Combien sont connectés parmi ceux qui sont activés, avec les jobs qu'ils exécutent et ceux qui en attendent un |
| **Calcul** | Le processeur utilisé |
| **Mémoire** | La mémoire utilisée |
| **Stockage** | Le remplissage du disque du dossier de données |

---

## Les derniers échecs

Les cinq derniers jobs qui ont échoué dans la période, chacun avec l'hôte sur lequel il a échoué et la raison. Un clic sur l'un d'eux ouvre le job, et le titre mène à [Échecs des hôtes](insights.html#host-failures).

---

## À quel point elle est à jour

La page lit les jobs toutes les 30 secondes, et aussitôt qu'un job, un runner ou un dépôt change. Le graphique suit toutes les minutes au maximum. Les vérifications de la page **Statut** interrogent d'autres systèmes et s'exécutent donc moins souvent : à l'ouverture de la page, toutes les 5 minutes ensuite, et avec **Actualiser**.
