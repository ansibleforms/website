---
layout: default
title: "Ce qui est envoyé"
nav_order: 1
permalink: /notifications/
translated_from: d1b166d8b1dfcd52317b257df2b7c905e52b3bd1
---

# Ce qui est envoyé
{: .no_toc }

Chaque message qu'AnsibleForms envoie, quand, et à qui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Messages sur les jobs

Un formulaire peut tenir les gens informés du déroulement de ses jobs. Ses notifications envoient des nouvelles par mail, Slack, Microsoft Teams, Telegram ou webhook : quand un job se termine avec un statut donné, ou quand quelque chose lui arrive, comme son lancement ou son approbation. Un patch nocturne qui échoue peut envoyer un mail à l'équipe d'exploitation et publier dans son canal Teams, alors qu'un passage réussi reste silencieux. Voir [Notifications de jobs](jobs.html).

---

## Demandes d'approbation

Un job qui a besoin d'une approbation la demande. L'`approval` du formulaire nomme les adresses mail et les canaux à solliciter, pour chaque étape quand l'approbation en a plusieurs, et chaque étape est sollicitée à son début. Depuis la 7.12.0, le message porte **Approuver** et **Rejeter**, qui ouvrent la revue du job dans AnsibleForms avec ce choix prêt, si bien qu'un approbateur décide en deux clics depuis un mail ou un chat ; avec une app Slack, il vote directement dans Slack. Une fois l'étape décidée, Slack et Teams reçoivent un court suivi disant qui l'a décidée et quand ; le message de Telegram ou d'une app Slack est modifié pour le dire. Voir [Demandes d'approbation](approvals.html).

---

## Dans l'application

Certains avis ne quittent jamais AnsibleForms. La cloche de l'en-tête compte ce qui vous attend, comme un job en attente de votre approbation, un job en pause ou un pull de dépôt échoué ; elle suit vos rôles et ne demande aucun réglage. Les notifications de bureau s'affichent depuis votre navigateur quand un job que vous avez lancé se termine ou qu'un job attend votre approbation ; vous les activez sous **Profil > Notifications**. Voir [Dans l'application](in-the-app.html).

---

## Par où c'est envoyé

Les mails et les messages de chat passent par les [canaux de notification](../notification-channels.html) qu'un admin ajoute sous **Connexions > Notifications** : serveurs mail, Microsoft 365, Slack, Microsoft Teams, Telegram et webhooks. Un formulaire nomme un canal par son nom, si bien que le webhook ou le mot de passe d'un canal change à un seul endroit. Les canaux peuvent aussi être gardés dans un dépôt ou dans le seed de configuration, comme le décrit [En code](as-code.html).

Un message qui ne peut pas être envoyé est écrit dans le journal. Il ne fait jamais échouer un job ni une approbation. Les mails sur les jobs et les approbations ont besoin de l'**URL racine publique** (**Système > Général**, onglet **Serveur**) : tant qu'elle est vide, aucun n'est envoyé.
