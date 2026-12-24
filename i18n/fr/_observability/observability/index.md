---
layout: default
title: "Les pages d'observabilité"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# Les pages d'observabilité
{: .no_toc }

Comment va l'instance en ce moment, et ce qui s'y est passé
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les pages

Depuis la 7.13.0, **Observabilité** dans l'en-tête ouvre les pages qui montrent comment va l'instance et ce qui s'y est passé. Rien ne s'y configure : cela reste sous **Paramètres**. Chaque page nécessite une [option de rôle](../repositories/role-options.html) :

| Page | Ce qu'elle montre | Option de rôle |
|---|---|---|
| [**Résumé**](summary.html) | Ce qui tourne en ce moment, comment s'est passée la journée et ce qui demande votre attention | `showObservability` |
| [**Topologie**](topology.html) | Les nœuds contrôleurs, les runners et les builders, et comment chacun est connecté | `showObservability` |
| [**Ressources**](resources.html) | Le processeur, la mémoire et le disque que le serveur utilise | `showObservability` |
| [**Statut**](status.html) | L'état de santé de l'instance et des systèmes dont elle dépend | `showObservability` |
| [**Journal d'audit**](audit-log.html) | Qui a modifié quoi, et si c'était autorisé | `showAuditLog` |
| [**Journal du serveur**](../production/logs.html) | Le journal propre du serveur, pour le dépannage | `showLogs` |

`showSettings` les ouvre toutes sauf **Journal du serveur**, qui demande toujours `showLogs`. Avant la 7.13.0, **Statut**, **Journal d'audit** et **Journal du serveur** étaient sous **Paramètres**.

---

## Pour d'autres outils

Un système de supervision, un outil de traçage ou un SIEM reçoit ses données sans ces pages :

| Page | Ce qu'elle montre |
|---|---|
| [Supervision](../production/monitoring.html) | Les sondes de santé et les métriques Prometheus |
| [Traçage](../production/tracing.html) | Une trace OpenTelemetry de chaque job |
| [Syslog](../production/logs.html#syslog) | Le journal du serveur et les entrées d'audit, envoyés au fil de leur écriture |
