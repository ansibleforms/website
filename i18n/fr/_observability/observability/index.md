---
layout: default
title: "Les pages d'observabilité"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# Les pages d'observabilité
{: .no_toc }

Comment va l'instance en ce moment, et ce qui s'y est passé
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les pages

Depuis la 7.13.0, **Observabilité** dans l'en-tête ouvre les pages qui montrent comment va l'instance et ce qui s'y est passé. Rien ne s'y configure : cela reste sous **Paramètres**. Depuis la 7.14.0, elles sont en cinq groupes :

| Groupe | Page | Ce qu'elle montre |
|---|---|---|
| **Vue d'ensemble** | [**Résumé**](summary.html) | Ce qui demande votre attention, les jobs d'une période et le système en un coup d'œil |
| | [**Jobs**](jobs.html) | Les jobs planifiés, en cours et en attente en ce moment, et ceux qui se sont terminés dans une période |
| | [**Topologie**](topology.html) | Les nœuds contrôleurs, les runners et les builders, et comment chacun est connecté |
| | [**Statut**](status.html) | L'état de santé de l'instance et des systèmes dont elle dépend |
| **Analyses** | [**Exécutions de formulaires**](insights.html#form-runs) | Combien de fois chaque formulaire s'exécute, combien d'exécutions réussissent et combien de temps elles prennent |
| | [**Changements des hôtes**](insights.html#host-changes) | Ce que les jobs ont modifié sur chaque hôte |
| | [**Échecs des hôtes**](insights.html#host-failures) | Ce qui a échoué sur chaque hôte, et pourquoi |
| | [**Approbations**](insights.html#approvals) | Comment chaque approbation s'est terminée, qui l'a décidée et combien de temps son job a attendu |
| **Ressources** | [**Calcul**](resources.html#compute) | Le processeur que le serveur utilise |
| | [**Mémoire**](resources.html#memory) | La mémoire que le serveur utilise |
| | [**Réseau**](resources.html#network) | Les requêtes HTTP que le serveur reçoit et envoie |
| | [**Stockage**](resources.html#storage) | L'espace disque, et la taille de chaque dossier persistant |
| **Connexions** | [**Dépôts**](connections.html#repositories) | Les pulls et les pushs, et pourquoi certains ont échoué |
| | [**Runners**](connections.html#runners) | Si les runners suivent le rythme des jobs |
| | [**Builders**](connections.html#builders) | La même chose pour les builders |
| | [**Notifications**](connections.html#notifications) | Les notifications envoyées, celles qui ne l'ont pas été, et pourquoi |
| **Journaux** | [**Journal d'audit**](audit-log.html) | Qui a modifié quoi, et si c'était autorisé |
| | [**Journal du serveur**](../production/logs.html#the-server-log-page) | Le journal propre du serveur, pour le dépannage |

En 7.13, il y avait **Résumé**, **Topologie**, **Ressources** (une seule page), **Statut** et les deux journaux. Avant la 7.13.0, **Statut**, **Journal d'audit** et **Journal du serveur** étaient sous **Paramètres**.

---

## Qui les voit

Chaque page nécessite une [option de rôle](../repositories/role-options.html) :

| Option de rôle | Ce qu'elle ouvre |
|---|---|
| `showObservability` | Toutes les pages sauf les deux journaux |
| `showAuditLog` | **Journal d'audit** |
| `showLogs` | **Journal du serveur** |

`showSettings` les ouvre toutes sauf **Journal du serveur**, qui demande toujours `showLogs`. Un utilisateur qui ne peut pas voir les jobs de tous les utilisateurs (`showAllJobLogs`) ne voit que ses propres jobs, et ceux qui attendent une approbation qu'il peut donner, sur **Résumé**, **Jobs**, les pages Analyses et **Notifications**.

---

## La période

Depuis la 7.14.0, une liste déroulante à côté du titre choisit les jours qu'une page affiche. **Topologie** et **Statut** n'en ont pas, car elles montrent l'état du moment :

| Choix | Ce qu'il couvre |
|---|---|
| **Aujourd'hui** | Depuis minuit ; une page s'ouvre dessus |
| **Cette semaine**, **La semaine dernière** | Une semaine commence le lundi |
| **Ce mois-ci**, **Le mois dernier** | Un mois civil |
| **90 derniers jours** | Tous les jours conservés, le nombre suit donc la durée de conservation des données de cette page, 365 jours au maximum |

Les jours sont ceux du fuseau horaire de vos [préférences](../profile/preferences.html). Seul **Journal du serveur** les compte dans le fuseau horaire du journal, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Cartes, graphique et tableau

Les pages avec une période se lisent toutes de la même façon, sauf **Résumé** et **Jobs**, qui ont leur propre disposition :

* **Les cartes** contiennent les chiffres de la période, comparés à ceux de la période précédente. Une période qui n'est pas terminée est comparée à la même partie de la précédente, donc cette semaine jusqu'à maintenant à la semaine dernière jusqu'au même moment. Un tiret signifie que la période précédente n'est pas conservée en entier.
* **Le graphique** a une barre par jour, ou par heure quand la période est d'un seul jour. Un clic sur une barre y limite les cartes et le tableau. Sur **Calcul**, **Mémoire**, **Réseau**, **Runners** et **Builders**, un clic sur un jour affiche aussi ses heures, et **Tous les jours** revient en arrière.
* **Une ligne** des pages Analyses, de **Dépôts** et de **Notifications** se clique aussi : les cartes et le graphique ne montrent alors que cette ligne.
* Un second clic sur la même barre ou la même ligne, un clic à côté ou Échap affiche de nouveau toute la période.
* **La recherche** porte sur toutes les colonnes, et un clic sur l'en-tête d'une colonne ouvre son [menu](../jobs/#the-jobs-page), pour trier et filtrer.
* **Colonnes** masque et affiche des colonnes, et **Exporter en CSV** enregistre les lignes que gardent la recherche et les filtres.

Les pages Analyses et **Notifications** lisent au maximum les 1000 dernières lignes de la période, et l'indiquent quand il y en a plus : choisissez une période plus courte pour les autres. **Exécutions de formulaires** n'a pas cette limite.

---

## Combien de temps les données sont conservées

Ce que montrent les pages vient de différents endroits, chacun avec sa propre limite d'âge :

| Pages | Durée de conservation |
|---|---|
| **Résumé**, **Jobs**, **Exécutions de formulaires**, **Changements des hôtes**, **Échecs des hôtes** | Aussi longtemps que les jobs : [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), 90 jours par défaut |
| **Approbations**, les pages Ressources, les pages Connexions | 90 jours, enregistrés à partir de la 7.14.0 |
| **Journal d'audit** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), 365 jours par défaut |
| **Journal du serveur** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), 90 jours par défaut |

---

## Les désactiver

Depuis la 7.14.0, l'interrupteur **Observabilité** sous **Paramètres > Apparence > Liens** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), activé par défaut) masque les pages pour tout le monde, admins compris. Il s'applique sans redémarrage.

Les deux journaux restent pour ceux qui peuvent les lire, et le lien dans l'en-tête s'appelle alors **Journaux**. Tant qu'il est désactivé, rien n'est ajouté à l'historique des approbations, des ressources et des connexions. Ce qui a été enregistré avant disparaît tout de même au bout de 90 jours.

---

## Pour d'autres outils

Un système de supervision, un outil de traçage ou un SIEM reçoit ses données sans ces pages :

| Page | Ce qu'elle montre |
|---|---|
| [Supervision](../production/monitoring.html) | Les sondes de santé et les métriques Prometheus |
| [Traçage](../production/tracing.html) | Une trace OpenTelemetry de chaque job |
| [Syslog](../production/logs.html#syslog) | Le journal du serveur et les entrées d'audit, envoyés au fil de leur écriture |
