---
layout: default
title: "Journal d'audit"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
---

# Journal d'audit
{: .no_toc }

Qui a modifié quoi, et si c'était autorisé
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Journal d'audit

La page **Journal d'audit** (dans **Observabilité > Journaux**) enregistre qui a modifié quoi, ce à quoi les fichiers de journaux répondent mal. Elle enregistre :

* chaque modification faite via l'API (`POST`, `PUT`, `PATCH`, `DELETE`), y compris les tentatives refusées avec 401 ou 403
* les connexions, avec le nom d'utilisateur essayé
* les événements de l'application elle-même, comme les sauvegardes nocturnes, les sauvegardes supprimées, les jobs purgés et les applications du seed de configuration

Chaque entrée a son heure, l'acteur (un utilisateur, ou l'application elle-même pour ses propres tâches), l'adresse IP du client, l'action, sa cible et son résultat : `success`, `failure` ou `denied`. Le chevron d'une ligne montre sa cible et ses détails tels qu'ils sont conservés. Les entrées ne peuvent être ni modifiées ni supprimées depuis la page. Les utilisateurs ayant l'option de rôle `showSettings` ou `showAuditLog` peuvent l'ouvrir.

L'adresse IP est celle que voit AnsibleForms, c'est-à-dire celle du proxy quand il tourne derrière un proxy. Mettez [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) au nombre ou aux adresses de vos proxies, et AnsibleForms enregistre à la place l'adresse du client que le proxy indique dans `X-Forwarded-For` ; voir [Reverse proxy](../production/reverse-proxy.html).

---

## Le lire

Depuis la 7.14.0, la page montre les entrées de la [période](./#the-period) choisie à côté du titre, aujourd'hui à l'ouverture. Ses cartes comparent la période avec la précédente :

| Carte | Ce qu'elle montre |
|---|---|
| **Entrées** | Les entrées de la période |
| **Utilisateurs** | De combien d'utilisateurs différents elles viennent |
| **Échec** | Les actions qui ont échoué |
| **Refusé** | Les actions qui ont été refusées |

Le graphique montre les entrées par résultat, et un clic sur un jour n'affiche que ce jour. Les jours et les heures sont dans le fuseau horaire de vos [préférences](../profile/preferences.html).

La recherche trouve les entrées dont chacun de ses mots figure dans l'une des colonnes. Un clic sur l'en-tête d'une colonne trie selon elle, ou filtre : **Heure** sur un premier et un dernier jour, qui remplacent alors la période, et **Utilisateur**, **Action** et **Résultat** sur une valeur.

**Colonnes** masque des colonnes, et **Exporter en CSV** enregistre toutes les entrées que gardent la recherche et les filtres, pas seulement la page affichée. Jusqu'à la 7.13, les filtres étaient au-dessus du tableau, avec une année, un mois et un jour au lieu de la période, et le bouton s'appelait **Télécharger**.

Un script obtient le même fichier depuis `/api/v2/audit/download`, et les nombres des cartes et du graphique, depuis la 7.14.0, depuis `/api/v2/audit/summary`.

---

## Le conserver hors de l'instance

Pour conserver le journal d'audit hors de l'instance, pour un SIEM, ajoutez un serveur syslog qui reçoit les entrées d'audit (voir [Syslog](../production/logs.html#syslog)). Chaque entrée est envoyée au moment où elle se produit, sous la forme d'une ligne `audit {...}` contenant l'entrée en JSON, quel que soit le niveau du serveur. La copie syslog n'est ni supprimée par la [conservation](../production/logs.html#retention), ni remplacée par une restauration de la base de données.
