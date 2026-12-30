---
layout: default
title: "Connexions"
nav_order: 8
translated_from: 83ae340d83d2e4415b4e58a361e8a3c7f1e3ffd7
---

# Connexions
{: .no_toc }

Si les dépôts, les runners, les builders et les notifications fonctionnent
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Depuis la 7.14.0, les pages Connexions montrent ce que deviennent les systèmes configurés sous **Paramètres > Connexions**. La [période, le graphique et le tableau](./#the-period) fonctionnent de la même façon sur toutes.

---

## Dépôts

Chaque pull et chaque push des [dépôts](../repositories/). Un clonage et une réinitialisation comptent comme des pulls :

| Carte | Ce qu'elle montre |
|---|---|
| **Pulls** | Les pulls, y compris ceux qui ont échoué |
| **Pushs** | Les pushs, y compris ceux qui ont échoué |
| **En échec** | Les pulls et les pushs qui ont échoué |
| **Durée moyenne** | Le temps qu'ont pris ceux qui ont réussi |

Le tableau a une ligne pour chacun : le dépôt, qui ou quoi l'a lancé, combien de temps il a pris, s'il a réussi et, quand il a échoué, l'erreur de git. Ce qui en lance un est un utilisateur, une planification, un workflow, le démarrage du serveur ou une modification des paramètres. Celui dont le nœud s'est arrêté en cours de route s'affiche comme **Interrompu**.

Les cartes et le graphique comptent chaque pull et chaque push, et le tableau liste les 1000 derniers. L'historique commence avec la 7.14.0 et est conservé 90 jours.

---

## Runners

Si les runners suivent le rythme, ou ont besoin de plus d'emplacements :

| Carte | Ce qu'elle montre |
|---|---|
| **En cours** | Les jobs en cours sur les emplacements de tous les runners, ceux qui attendent un emplacement, et combien de runners sont connectés. Elle porte la mention **Déconnecté** quand l'un d'eux ne l'est pas, et **Complet** quand il ne reste aucun emplacement |
| **Maximum simultané** | Le plus grand nombre de jobs exécutés en même temps dans la période, et la moyenne |
| **Jobs terminés** | Les jobs qui se sont terminés, et combien d'entre eux ont échoué |
| **Temps avec attente** | Pendant combien de temps au moins un job a attendu un emplacement |

Le graphique montre les jobs terminés selon la façon dont ils se sont terminés. Le tableau a une ligne par heure et par runner, avec les mêmes chiffres et le temps pendant lequel le runner était déconnecté.

Quand des jobs attendent souvent, donnez plus d'emplacements aux runners ou ajoutez un runner. AWX, Jenkins et les autres produits externes ont leur propre file d'attente, qu'AnsibleForms ne voit pas : leurs jobs comptent tous comme en cours.

L'historique commence avec la 7.14.0 et est conservé 90 jours. Les jobs terminés sont lus dans les jobs, les jours d'avant les montrent donc aussi.

---

## Builders

La même page pour les [builders](../rte/builder.html), à propos des images qu'ils construisent : les cartes, le graphique, le tableau et l'historique sont ceux de **Runners**.

---

## Notifications

Les notifications qu'AnsibleForms a envoyées par les [canaux](../notification-channels.html), et celles qu'il n'a pas envoyées :

| Carte | Ce qu'elle montre |
|---|---|
| **Notifications** | Toutes, une par canal |
| **Taux de réussite** | La part qui a été envoyée, parmi celles envoyées ou en échec |
| **Échec** | Celles qui n'ont pas pu être envoyées |
| **Ignorée** | Celles qui n'ont pas été tentées, par exemple quand le canal est désactivé ou qu'il n'y a pas de serveur mail |

Le tableau a une ligne pour chacune : le canal et son type, ce dont il s'agissait, le formulaire, les destinataires d'un mail, le résultat et la raison. Le numéro du job ouvre le job. Le message lui-même n'est pas conservé.

L'historique commence avec la 7.14.0 et est conservé 90 jours.
