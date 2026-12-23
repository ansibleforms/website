---
layout: default
title: "Dernière utilisation et exécutions"
parent: "Jobs enregistrés"
nav_order: 3
translated_from: 6fb75afa213169f189dbf21109b9ff674ce335e5
---

# Dernière utilisation et exécutions
{: .no_toc }

Quand un job enregistré a été utilisé pour la dernière fois, et les jobs lancés à partir de lui
{: .fs-6 .fw-300 }

---

Pour ceux qui tiennent la liste en ordre : quels jobs enregistrés servent encore.

Depuis la 7.7.0, un job enregistré garde sa dernière utilisation et les jobs lancés depuis lui, pour savoir lesquels servent encore.

Ces lancements comptent comme une utilisation d'un job enregistré :

| Lancement | Quand il compte |
|---|---|
| Le formulaire ouvert depuis lui (**Ouvrir dans le formulaire**), ou rempli avec **Charger depuis le stockage** | Quand le job est lancé |
| **Exécuter plus tard** depuis ce formulaire | Quand l'exécution planifiée se déclenche, pas quand elle est planifiée |
| Une **relance** d'un job lancé depuis lui | Quand la relance démarre, avec les mêmes valeurs ou des valeurs modifiées |
| `launch_job` ou `plan_job` de MCP avec lui | Comme ci-dessus |

Les exécutions d'une planification ne comptent jamais, même celles d'une planification créée depuis un job enregistré : une planification garde sa propre copie des valeurs. Un lancement ne compte que si l'utilisateur peut voir le job enregistré ; s'il a été supprimé ou masqué depuis, il est ignoré et le job s'exécute quand même.

La page du job indique le job enregistré depuis lequel il a été lancé, avec un lien, si vous pouvez le voir. L'onglet **Exécutions** de la page du job enregistré liste les jobs lancés depuis lui que vous pouvez voir, avec leur statut, leur début, leur fin et leur durée.
