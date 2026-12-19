---
layout: default
title: Notifications
nav_order: 1
permalink: /notifications/
translated_from: b22a59a5bace18204c53c26d766d1b09035f1166
---

# Notifications
{: .no_toc }

Ce qu'AnsibleForms dit à qui, quand, et par où il l'envoie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Ce qui est envoyé

AnsibleForms informe sur les jobs de trois façons : un mail ou un message de canal demandé par un formulaire, une demande d'approbation, et ce qui s'affiche dans l'application elle-même.

| Quoi | Quand | À qui | Défini dans |
|---|---|---|---|
| [Notifications de jobs](notifications/jobs.html) | Un job se termine, ou quelque chose lui arrive (lancé, approuvé, supprimé...) | Les `recipients` et `channels` du formulaire | Les `notifications` du formulaire |
| [Demandes d'approbation](notifications/approvals.html) | Un job attend une approbation, à chaque étape ; un court suivi une fois l'étape décidée | Les `notifications` et `channels` de l'approbation | L'`approval` du formulaire |
| [La cloche](notifications/in-the-app.html#the-bell) | Quelque chose vous attend : un job en pause, une approbation, un runner, un pull échoué | Vous, dans l'en-tête | Rien : elle suit vos rôles |
| [Notifications de bureau](notifications/in-the-app.html#desktop-notifications) | Un job que vous avez lancé se termine, un job attend votre approbation | Vous, dans ce navigateur | **Profil > Préférences** |

---

## Par où c'est envoyé

Les mails et messages de canal passent par les [canaux de notification](notification-channels.html) qu'un admin ajoute sous **Connexions > Notifications** : serveurs mail, Microsoft 365, Slack, Microsoft Teams, Telegram et webhooks. Un formulaire les nomme par leur nom. Ils peuvent aussi être gardés dans un dépôt ou dans le config seed : voir [En code](notifications/as-code.html).

Une notification qui ne peut pas être envoyée est écrite dans le journal ; elle ne fait jamais échouer un job ni une approbation.

---

## Dans cette section

| Page | Ce qu'elle couvre |
|---|---|
| [Canaux de notification](notification-channels.html) | Les serveurs mail et canaux de chat, une page par type |
| [Notifications de jobs](notifications/jobs.html) | Les `notifications` d'un formulaire : qui entend parler de ses jobs, et quand |
| [Demandes d'approbation](notifications/approvals.html) | Demander une approbation, Approuver et Rejeter depuis le message, le suivi |
| [Dans l'application](notifications/in-the-app.html) | La cloche et les notifications de bureau |
| [En code](notifications/as-code.html) | Les canaux dans un dépôt ou dans le config seed |
