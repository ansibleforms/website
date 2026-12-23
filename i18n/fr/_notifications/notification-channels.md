---
layout: default
title: "Canaux"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# Canaux de notification
{: .no_toc }

Où vont les messages : mail, Slack, Teams, Telegram, webhooks
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce qu'est un canal

Un canal de notification est un endroit où AnsibleForms peut envoyer un message : un serveur mail, un canal Slack, un canal Microsoft Teams, un chat Telegram ou toute adresse web qui accepte du JSON. Un admin ajoute les canaux une fois, puis les formulaires les nomment dans leurs `notifications` et leur `approval` avec `channels:`. Un formulaire de patch nocturne peut nommer `ops-teams`, et quand le webhook Teams change, vous le changez sur ce seul canal, pas dans chaque formulaire.

Un message qui ne peut pas être envoyé est écrit dans le journal. Il ne fait jamais échouer le job ni l'approbation qu'il concernait.

---

## Les types

Chaque canal a un type, choisi à sa création. Chacun a ici sa propre page :

- [Mail](notification-channels/mail.html) : du mail via un serveur SMTP, le choix le plus courant pour les demandes d'approbation.
- [Microsoft 365](notification-channels/microsoft-365.html) : du mail via Microsoft 365 avec une inscription d'application au lieu d'un mot de passe, depuis la 7.6.0.
- [Slack](notification-channels/slack.html) : un message dans un canal Slack, par un webhook entrant ou, depuis la 7.12.0, une app Slack.
- [Microsoft Teams](notification-channels/teams.html) : une carte dans un canal Teams, par un webhook Workflows.
- [Telegram](notification-channels/telegram.html) : un message d'un bot dans un chat Telegram.
- [Webhook](notification-channels/webhook.html) : une requête JSON vers n'importe quel endpoint HTTP, comme un outil de tickets, construite à partir d'un modèle.

Depuis la 7.12.0, une demande d'approbation envoyée vers Slack, Teams, Telegram ou par mail porte **Approuver** et **Rejeter** en plus du lien vers le job. Voir [Demandes d'approbation](notifications/approvals.html).

---

## Ajouter un canal

Les canaux se trouvent sous **Connexions > Notifications**. La liste montre si chaque canal est activé, son nom, son type et sa description ; le serveur mail par défaut a une pastille **Par défaut** après son type.

**Ajouter un canal de notification** ouvre une boîte de dialogue par étapes. D'abord le **Canal** : son nom, que les formulaires écrivent dans `channels:`, et une description facultative. Puis le **Type**, qui ne peut plus changer ensuite. Les étapes suivantes dépendent du type et sont expliquées sur sa page : un canal mail demande son identifiant et son expéditeur, un canal Slack son mode d'envoi, puis son webhook ou son app Slack, un canal Teams son webhook, un canal Telegram son bot, un webhook son endpoint et son contenu.

Une fois le canal créé, une ligne ouvre sa page, avec les autres étapes en onglets après **Détails**, et **Envoyer un test**, **Supprimer** et **Enregistrer** en haut à droite. Dans **Détails**, l'interrupteur **Activé** active ou désactive le canal ; un canal désactivé est ignoré et le journal l'indique. Un canal mail y a aussi l'interrupteur **Par défaut** ; il ne se désactive qu'en définissant un autre canal par défaut. Les deux sont écrits par **Enregistrer**. Le menu de ligne propose les mêmes actions : **Modifier**, **Activer** ou **Désactiver**, **Définir par défaut** pour le mail, **Envoyer un test** et **Supprimer**.

---

## Qui peut modifier les canaux

Les admins, et les utilisateurs avec l'option de rôle `showConnectionsSettings`. Un tel utilisateur ne peut pas choisir un identifiant que seul un admin peut nommer (voir [Qui peut modifier un identifiant](credentials.html#who-may-change-a-credential)). Quand il change l'endroit où un canal envoie, comme l'adresse d'un webhook ou une adresse de Bot API Telegram, le canal perd l'identifiant qu'il nommait, sauf s'il en choisit un dans la même modification : un jeton n'est ainsi jamais envoyé vers un nouvel endroit sans que quelqu'un l'ait choisi. Sur un canal mail qui envoie par Microsoft 365, seul un admin peut modifier **Expéditeur mail** et **Envoyer par**.

Un canal déclaré dans le [seed de configuration](seed/) est en lecture seule sur cette page, et peut toujours être testé. Les canaux peuvent aussi être gardés dans un dépôt ; voir [En code](notifications/as-code.html).
