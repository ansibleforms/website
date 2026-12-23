---
layout: default
title: "Approbations"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Approbations
{: .no_toc }

Approuver ou rejeter les jobs qui vous attendent, et confier vos approbations en votre absence
{: .fs-6 .fw-300 }

---

Pour tous ceux qui approuvent des jobs : ce qui vous attend, et qui répond en votre absence.

---

## Comment fonctionnent les approbations

Un formulaire peut demander une approbation avant de s'exécuter, ou entre deux de ses étapes. Son job attend alors que les personnes nommées par le formulaire aient répondu, puis continue ou se termine selon leur réponse.

Vous pouvez répondre dans l'application, ou partir d'un message : depuis la 7.12.0, une demande dans Slack, Microsoft Teams, Telegram ou votre messagerie porte **Approuver** et **Rejeter**. Avec une [app Slack](../notification-channels/slack.html#voting-from-slack), vous votez dans Slack même ; les autres ouvrent le job dans AnsibleForms, où vous confirmez (voir [Où vous pouvez répondre](approvals/answering.html#where-you-can-answer)).

En votre absence, une délégation permet à quelqu'un d'autre de répondre pour vous. La façon dont un formulaire demande une approbation est décrite dans [Points d'approbation](../forms/approval.html), pour ceux qui construisent les formulaires.

---

## Ce qu'une approbation peut faire

La version 7.12.0 a apporté tout ceci. Le formulaire définit les approbateurs, les étapes et le délai ; le reste est disponible pour toute approbation :

| Quoi | Ce que cela signifie pour vous | En savoir plus |
|---|---|---|
| **Plusieurs approbateurs (quorum)** | Le job attend qu'assez de personnes différentes aient approuvé, par exemple 2 sur 3 | [Plusieurs approbateurs](../forms/approval.html#several-approvers) |
| **Étapes** | Un groupe approuve après l'autre, chaque étape avec ses propres approbateurs et son quorum | [Approbateurs et étapes](../forms/approval.html#approvers-and-stages) |
| **Groupes et utilisateurs** | Les approbateurs sont nommés par groupe ou par utilisateur, en plus du rôle | [Approbateurs et étapes](../forms/approval.html#approvers-and-stages) |
| **Délai** | Quand personne ne décide à temps, le job est rejeté, ou approuvé, automatiquement | [Un délai](../forms/approval.html#a-time-limit) |
| **Délégation** | Un utilisateur, un groupe ou un rôle répond pour vous en votre absence | [Déléguer vos approbations](approvals/delegating.html) |
| **Répondre depuis un message** | Slack, Teams, Telegram et les mails portent **Approuver** et **Rejeter** | [Où vous pouvez répondre](approvals/answering.html#where-you-can-answer) |
| **Commentaires et votes** | Vous dites pourquoi, et le job montre qui a voté, quand et pour qui | [Qui a voté](approvals/answering.html#who-voted) |

Deux règles garantissent qu'une deuxième personne regarde : depuis la 7.3.0, vous n'approuvez pas un job que vous avez lancé, et depuis la 7.12.0, vous n'approuvez pas deux étapes du même job. Un formulaire peut lever l'une ou l'autre.

---

## Dans cette section

Chaque sujet a sa propre page :

| Page | Contenu |
|---|---|
| [Répondre à une approbation](approvals/answering.html) | Approuver ou rejeter un job dans l'application, dans Slack, ou depuis un message dans Teams, Telegram ou votre messagerie |
| [Déléguer vos approbations](approvals/delegating.html) | Laisser quelqu'un d'autre approuver pour vous en votre absence |
| [Gérer les délégations](approvals/managing.html) | Qui peut déléguer, et les délégations de tous les utilisateurs |
