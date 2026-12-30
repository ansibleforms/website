---
layout: default
title: "Topologie"
nav_order: 4
translated_from: c6ec644e937714e068b3512b53e69d795f0d2cf7
---

# Topologie
{: .no_toc }

Les nœuds contrôleurs, les runners et les builders, et comment chacun est connecté
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le graphe

Les nœuds contrôleurs sont à gauche, les builders à droite et les runners en dessous. Le trait vers chacun est plein tant qu'il est connecté, et en pointillés sinon. Le graphe se déplace, se zoome et s'ouvre en plein écran. Il s'actualise toutes les 10 secondes, et **Actualiser** interroge de nouveau chaque runner. Le champ de recherche garde les runners et les builders dont la carte contient le texte, comme un nom ou un état.

---

## Les détails d'une carte

Un clic sur une carte montre ce que l'on en sait :

* Son état, et la raison quand il n'est pas connecté
* Sa version, signalée quand elle est plus ancienne que celle du contrôleur
* Les jobs qu'il exécute en ce moment
* **Activé** pour un runner ou un builder, qui l'active ou le désactive immédiatement ; celui qui est déclaré dans le [seed de configuration](../seed/) se modifie là
* **Tester la connexion** et un bouton vers sa page, pour un utilisateur qui peut ouvrir cette page

Un runner ou un builder en attente d'approbation y est approuvé ou rejeté, par un utilisateur qui en a le droit.

---

## Ajouter un runner ou un builder

Un admin peut ajouter un runner depuis cette page, et un utilisateur ayant l'option de rôle `manageBuilders` un builder. Depuis la 7.14.0, ce dernier a aussi besoin de l'accès aux paramètres de connexions (`showConnectionsSettings`). Les fenêtres sont celles de **Paramètres > Connexions**.
