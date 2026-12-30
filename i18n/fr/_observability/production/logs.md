---
layout: default
title: "Journal du serveur"
nav_order: 10
translated_from: 5a21053e013038afa1d7b7b60663d9c86a2ee0c2
---

# Journal du serveur
{: .no_toc }

Les fichiers de journaux, syslog, et la durée de conservation des jobs et des entrées d'audit
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Fichiers de journaux

AnsibleForms écrit deux journaux à rotation quotidienne dans [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), compresse les jours plus anciens et les conserve pendant [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) (90 par défaut depuis la 7.6.0, 30 auparavant ; `0` garde tous les fichiers ; une modification sur la page de paramètres s'applique immédiatement) :

* `ansibleforms.<date>.log` : tout ce qui est au niveau [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) et au-dessus
* `ansibleforms.errors.<date>.log` : les erreurs uniquement

La console, lue avec `docker logs` ou `kubectl logs`, suit aussi `LOG_LEVEL` depuis la 7.14.0 ; jusqu'à la 7.13, elle avait son propre niveau, `LOG_CONSOLE_LEVEL`. La valeur par défaut, `notice`, convient à la production ; n'utilisez `info` ou `debug` que pendant un dépannage, et laissez [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) désactivée. Le niveau peut être modifié sur les pages de paramètres sans redémarrage.

Depuis la 7.14.0, ce qui fonctionne encore mais sera supprimé dans une version ultérieure, comme un ancien paramètre ou une ancienne variable, est journalisé avec un niveau propre, `deprecated`, au lieu de `warning`. Tout `LOG_LEVEL` qui garde les avertissements le garde. Une variable qu'AnsibleForms ne lit plus, comme `LOG_CONSOLE_LEVEL`, y est nommée au démarrage tant qu'elle est encore définie.

---

## La page Journal du serveur

La page, sous **Observabilité > Journaux**, montre le journal aux utilisateurs ayant l'option de rôle `showLogs`. Depuis la 7.14.0, c'est un tableau de toutes les lignes de la [période](../observability/#the-period) choisie à côté du titre, aujourd'hui à l'ouverture, les plus récentes en premier. Ses cartes comparent la période avec la précédente :

| Carte | Ce qu'elle compte |
|---|---|
| **Entrées** | Toutes les lignes de la période |
| **Erreurs** | Les lignes de niveau `error` et celles plus graves |
| **Avertissements** | Les lignes de niveau `warning` |
| **Obsolète** | Les lignes de niveau `deprecated` |

Le graphique montre la même chose par jour, et un clic sur un jour n'affiche que ce jour. Le tableau est relu toutes les 2 secondes tant qu'il contient aujourd'hui. Les nouvelles lignes attendent pendant que vous en lisez de plus anciennes, et **Nouvelles lignes** vous y amène.

La recherche trouve un texte dans l'heure, le niveau ou le message, en majuscules ou en minuscules. Une partie de l'identifiant d'une requête donne toutes les lignes de cette requête. Un clic sur l'en-tête de **Heure** filtre sur un premier et un dernier jour, qui remplacent alors la période, et sur celui de **Niveau**, sur les niveaux.

**Colonnes** masque des colonnes, et **Exporter en CSV** enregistre toutes les lignes que gardent la recherche et les filtres, pas seulement la page affichée. Les heures sont dans le fuseau horaire de vos [préférences](../profile/preferences.html), mais les jours et les heures de la période et du graphique sont ceux du journal, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

Jusqu'à la 7.13, la page affichait un jour à la fois sous forme de texte, ses `LOG_VIEW_LINES` dernières lignes, avec une recherche par expression régulière et un bouton **Télécharger** pour le jour entier. Un script obtient toujours le fichier d'un jour depuis `/api/v2/log/download?date=2026-12-24`, celui d'aujourd'hui sans date.

---

## Lignes JSON

Pour un collecteur de journaux comme Loki, ELK ou Splunk, mettez [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) à `json`. Chaque ligne, sur la console et dans les fichiers, est alors un objet JSON au lieu de `<time> <level>: <message>` :

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Champ | Contenu |
|-------|---------|
| `time` | L'heure, en ISO 8601 UTC |
| `level` | Le niveau de journalisation, `deprecated` compris (depuis la 7.14.0) |
| `message` | Le message |
| `requestId` | La requête à laquelle appartient la ligne, quand elle a été écrite pendant le traitement d'une requête |
| `traceId` | La [trace](tracing.html) du job auquel appartient la ligne, sur les lignes du lancement d'un job tracé (depuis la 7.13.0) |
| `role` | Le rôle du processus, [`AF_ROLE`](scaling.html), ou `all` quand il n'est pas défini |
| `host` | Le nom d'hôte de la machine ou du conteneur où tourne le processus |

Chaque requête reçoit un id : l'en-tête `X-Request-Id` qu'a envoyé un reverse proxy, ou un nouveau. Il est renvoyé dans l'en-tête `X-Request-Id` de la réponse et porté par chaque ligne écrite pendant le traitement de la requête (sous la forme `[req <id>]` dans les lignes texte), si bien qu'une requête peut être suivie à travers le journal et rapprochée de celle du proxy. Une modification sur la page de paramètres s'applique immédiatement.

---

## Syslog

Les serveurs syslog se gèrent dans **Paramètres > Connexions > Syslog**, afin qu'un serveur syslog ou un SIEM reçoive le journal au fil de son écriture. Vous pouvez ajouter plusieurs serveurs, et chacun a ses propres paramètres :

| Paramètre | Ce qu'il fait |
|---------|--------------|
| Activé | Seuls les serveurs activés reçoivent quelque chose, un serveur peut donc être mis en pause sans être supprimé ; **Activer** et **Désactiver** dans son menu de ligne le basculent aussi |
| Protocole | `udp4` (par défaut), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` ou `unix-connect` |
| Hôte et port | Le serveur de destination, port `514` par défaut ; un protocole `unix` prend à la place un chemin de socket |
| Reçoit | Le journal du serveur, les entrées d'audit, ou les deux (par défaut pour un nouveau serveur) |
| Niveau | Le niveau le plus bas du journal du serveur qu'il reçoit, `info` par défaut ; les entrées d'audit sont toujours envoyées. Une ligne `deprecated` est envoyée comme un avertissement |
| Format | `BSD` (RFC 3164, par défaut) ou `RFC 5424` |
| Nom de l'application | Le nom que portent les lignes, `AnsibleForms` par défaut |
| Hôte source | Le nom d'hôte que portent les lignes, `localhost` par défaut |

Une modification s'applique sur chaque nœud sans redémarrage, et la page du serveur a un bouton **Envoyer un message de test** qui lui envoie un message de test. Un serveur injoignable n'arrête jamais l'application : l'erreur est écrite sur la console.

Depuis la 7.3.0, les serveurs syslog nécessitent les droits complets sur les paramètres, l'option de rôle [`showSettings`](../repositories/role-options.html) : l'accès aux seuls paramètres de connexions ne suffit pas, car un serveur syslog reçoit le journal du serveur et les entrées d'audit.

Les variables `LOG_SYSLOG_*` des versions précédentes sont obsolètes depuis la 7. Le premier démarrage qui trouve [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) définie les importe une fois comme serveur `syslog`, qui reçoit le journal du serveur comme avant, puis les ignore par la suite. Retirez-les de l'environnement après ce premier démarrage, et gérez le serveur sur la page de paramètres.

---

## Conservation

Deux tâches quotidiennes avec un paramètre empêchent la base de données de grossir sans limite :

| Variable | Défaut | S'exécute à | Supprime |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | Les entrées d'audit plus anciennes que cela |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | Les jobs terminés plus anciens que cela, avec leur sortie |

`0` garde tout pour les deux. Deux autres tâches quotidiennes font le ménage : à 3:00, les jetons de rafraîchissement stockés de plus de 30 jours, les révocations de jetons expirées et les jetons d'API expirés sont supprimés, et à 4:00 les [jobs enregistrés](../jobs/stored-jobs.html) dont l'échéance est passée, ou que personne n'a utilisés pendant [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (depuis la 7.7.0, `0` par défaut : jamais). Les heures sont dans le fuseau horaire de [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), et c'est le worker qui exécute ces tâches.

Ce sont les heures par défaut. Depuis la 7.8.0, chacune de ces tâches est une [tâche système](../jobs/system-tasks.html) sous **Jobs > Système**, où un admin modifie quand elle s'exécute, la désactive (depuis la 7.9.0) et voit chaque exécution avec son résultat.

La sortie des jobs est généralement la table qui grossit le plus vite : la page **Statut** indique sa taille et avertit quand elle dépasse 1 Go sans conservation définie. Les jobs en cours et les jobs en attente d'approbation ne sont jamais supprimés. Choisissez une conservation des jobs qui corresponde à vos exigences d'audit, et gardez le journal d'audit au moins aussi longtemps.
