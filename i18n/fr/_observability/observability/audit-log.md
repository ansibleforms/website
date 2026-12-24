---
layout: default
title: "Journal d'audit"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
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

Chaque entrée a son heure, l'acteur (un utilisateur, ou l'application elle-même pour ses propres tâches), l'adresse IP du client, l'action, sa cible et son résultat : `success`, `failure` ou `denied`. La page filtre sur l'acteur, l'action, le résultat et, depuis la 7.7.0, une année, un mois ou un jour, et **Télécharger** enregistre les entrées dans un fichier CSV. Les utilisateurs ayant l'option de rôle `showSettings` ou `showAuditLog` peuvent l'ouvrir.

L'adresse IP est celle que voit AnsibleForms, c'est-à-dire celle du proxy quand il tourne derrière un proxy. Mettez [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) au nombre ou aux adresses de vos proxies, et AnsibleForms enregistre à la place l'adresse du client que le proxy indique dans `X-Forwarded-For` ; voir [Reverse proxy](../production/reverse-proxy.html).

---

## Le conserver hors de l'instance

Pour conserver le journal d'audit hors de l'instance, pour un SIEM, ajoutez un serveur syslog qui reçoit les entrées d'audit (voir [Syslog](../production/logs.html#syslog)). Chaque entrée est envoyée au moment où elle se produit, sous la forme d'une ligne `audit {...}` contenant l'entrée en JSON, quel que soit le niveau du serveur. La copie syslog n'est ni supprimée par la [conservation](../production/logs.html#retention), ni remplacée par une restauration de la base de données.
