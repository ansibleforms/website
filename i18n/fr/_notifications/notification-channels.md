---
layout: default
title: Canaux de notification
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: 7cfc2749d565772022e6c0d8ecf41493a0513790
---

# Canaux de notification
{: .no_toc }

Envoyez les demandes d'approbation et les notifications de job par mail, vers Slack, Microsoft Teams, Telegram ou n'importe quel webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour les administrateurs : ajoutez les serveurs mail et les canaux de chat vers lesquels les formulaires envoient leurs notifications et leurs approbations.

---

## Dans cette section

| Page | Ce qu'elle couvre |
|---|---|
| [Mail](notification-channels/mail.html) | Les serveurs mail, celui par défaut, et la façon dont ils se connectent |
| [Microsoft 365](notification-channels/microsoft-365.html) | Le mail via Microsoft 365 avec OAuth2, depuis la 7.6.0 |
| [Slack](notification-channels/slack.html) | Le webhook entrant d'un canal Slack |
| [Microsoft Teams](notification-channels/teams.html) | Le webhook Workflows d'un canal Teams |
| [Telegram](notification-channels/telegram.html) | Un bot qui publie dans un chat Telegram |
| [Webhook](notification-channels/webhook.html) | Une requête JSON vers n'importe quel endpoint HTTP |
| [Tester un canal](notification-channels/testing.html) | Envoyer un test, et ce que cela prouve |


---

## Fonctionnement

Un **canal de notification** est un endroit où vont les notifications, ajouté dans **Connexions > Notifications**. Chaque canal a l'un de ces types :

| Type | Ce qu'il envoie |
|---|---|
| Mail | Du mail via un serveur SMTP ou Microsoft 365 : demandes d'approbation et notifications de job. |
| Slack | Un message dans un canal Slack, via son webhook entrant, avec un bouton vers le job (et Approuver et Rejeter pour une approbation). |
| Microsoft Teams | Une carte dans un canal Teams, via un webhook Workflows, avec un bouton vers le job (et Approuver et Rejeter pour une approbation). |
| Telegram | Un message d'un bot dans un chat Telegram, avec un lien vers le job. |
| Webhook | Une requête JSON vers n'importe quel endpoint HTTP, construite à partir d'un modèle. |

Un formulaire nomme ses canaux dans ses [notifications](notifications/jobs.html) et son [approbation](notifications/approvals.html), avec `channels:`. Une notification qui ne peut pas être envoyée est écrite dans le journal ; elle ne fait jamais échouer le job ni l'approbation.

---

## La page des notifications

La page **Connexions > Notifications** liste chaque canal avec ces colonnes :

| Colonne | Signification |
|---|---|
| Activé | Si des notifications lui sont envoyées, voir [Notifications de jobs](notifications/jobs.html#how-the-channels-are-used). |
| Nom | Comment les formulaires y font référence dans `channels:`. |
| Type | Mail, Slack, Microsoft Teams, Telegram ou Webhook. Le canal mail par défaut affiche une pastille **Par défaut** après son type. |
| Description | À quoi sert le canal. |

**Ajouter un canal de notification** ouvre une boîte de dialogue : **Canal** (nom et description), **Type**, puis les étapes du type choisi. Le type est défini à la création du canal et ne change plus. Une ligne ouvre la page du canal, avec les mêmes étapes en onglets après **Détails**, et **Envoyer un test**, **Supprimer** et **Enregistrer** en haut à droite. Le menu de ligne propose **Modifier**, **Activer** ou **Désactiver** (selon le cas), **Définir par défaut** (mail), **Envoyer un test** et **Supprimer**.

L'onglet **Détails** de la page d'un canal contient l'interrupteur **Activé**, qui est enregistré immédiatement, et pour le mail l'interrupteur **Par défaut**, qui est enregistré avec **Enregistrer**.

Un utilisateur qui ouvre ces pages avec `showConnectionsSettings` mais sans le rôle admin ne peut pas choisir un identifiant que seul un admin peut nommer, voir [Qui peut modifier un identifiant](credentials.html#who-may-change-a-credential). Quand un tel utilisateur change l'endroit où un canal envoie (l'url d'un webhook ou sa vérification de certificat, une adresse de Bot API Telegram), le canal perd l'identifiant qu'il nommait, sauf s'il en choisit un dans la même modification.

Un canal déclaré dans le [seed de configuration](seed/) est en lecture seule sur cette page, et peut toujours être testé.

