---
layout: default
title: "Répondre à une approbation"
parent: "Approbations"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Répondre à une approbation
{: .no_toc }

Approuver ou rejeter un job dans l'application, dans Slack, ou depuis un message dans Teams, Telegram ou votre messagerie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Pour tous ceux qui approuvent des jobs : où les demandes vous parviennent, comment y répondre, et ce que fait votre réponse.

---

## Les jobs qui vous attendent

Un formulaire peut avoir un [point d'approbation](../../forms/approval.html) : son job s'y arrête, au statut `approve`, jusqu'à ce que les personnes qu'il nomme aient répondu. Vous l'apprenez à plusieurs endroits :

- **La cloche** de l'en-tête compte les jobs en attente d'une approbation que vous pouvez donner (voir [Dans l'application](../../notifications/in-the-app.html)).
- **Jobs > En attente d'approbation** les liste.
- **Une notification de bureau**, si vous les avez activées (voir [Notifications](../notifications.html)).
- **Un message** dans Slack, Microsoft Teams, Telegram ou votre messagerie, quand le formulaire en envoie un là.

---

## Où vous pouvez répondre

Depuis la 7.12.0, un message porte aussi **Approuver** et **Rejeter**, si bien que vous pouvez partir de l'endroit où vous le lisez :

| Où | Ce que font Approuver et Rejeter |
|---|---|
| **L'application** | Décider dans la revue du job, avec un commentaire si vous le souhaitez |
| **Slack**, par une app Slack | Voter dans Slack même, après que Slack vous a demandé de confirmer |
| **Slack**, par un webhook | Ouvrir la revue du job dans AnsibleForms, où vous confirmez |
| **Microsoft Teams** | Ouvrir la revue du job dans AnsibleForms, où vous confirmez |
| **Telegram** | Ouvrir la revue du job dans AnsibleForms, où vous confirmez ; ce sont des liens dans le texte |
| **Mail** | Ouvrir la revue du job dans AnsibleForms, où vous confirmez |
| **Une notification de bureau**, dans Chrome et Edge | Voter immédiatement, sans ouvrir l'application |

Si vous n'êtes pas connecté, un lien vous fait d'abord passer par la connexion, puis vous mène à la revue. Un lien dont l'approbation est déjà décidée le dit et ne change rien.

Un admin choisit comment fonctionne Slack quand il ajoute le canal (voir [Voter depuis Slack](../../notification-channels/slack.html#voting-from-slack)). Pour voter dans Slack, votre compte Slack doit avoir la même adresse mail que votre utilisateur AnsibleForms. Si vous vous connectez par un annuaire ou l'authentification unique, vous devez vous être déjà connecté à AnsibleForms. L'aspect de chaque message est décrit dans [Demandes d'approbation](../../notifications/approvals.html).

---

## Approuver ou rejeter

**Examiner l'approbation**, sur la page du job ou dans le menu de sa ligne, montre ce qui est demandé, le formulaire, qui a lancé le job et quand. Cela montre aussi combien d'approbations le job a déjà reçues et quand la demande expire, si le formulaire les définit ou si, depuis la 7.14.0, l'instance a une [limite de temps](../../forms/approval.html#a-time-limit).

| Réponse | Ce qui se passe |
|---|---|
| **Approuver** | Le job continue, ou attend les autres approbateurs ou son étape suivante |
| **Rejeter** | Le job se termine en `rejected`, quoi qu'aient dit les autres approbateurs. Dans un [workflow](../../workflows/running.html#approvals), seule l'approbation échoue, et le workflow continue le long de ses liens *en cas d'échec* |

Depuis la 7.12.0, vous pouvez ajouter un **Commentaire**, comme un numéro de ticket ou la raison d'un rejet. Il est conservé avec votre vote. Un vote depuis Slack ou depuis une notification de bureau n'a pas de commentaire.

Vous votez une seule fois sur une approbation, et ne pouvez plus changer votre vote ensuite.

---

## Ce que vous ne pouvez pas approuver

Un approbateur peut être refusé dans deux cas, pour que plus d'une personne examine un job :

- **Un job que vous avez lancé vous-même**, sauf si son formulaire définit `allowSelf`. Si vous êtes l'un de ses approbateurs, vous pouvez quand même le rejeter, pour le retirer.
- **Une deuxième étape du même job** (depuis la 7.12.0), quand vous en avez approuvé une précédente, sauf si son formulaire définit `allowSameApprover`.

Aucun des deux ne s'applique à un admin, qui peut approuver n'importe quel job.

---

## Plusieurs approbateurs, étapes et délais

Depuis la 7.12.0, un formulaire peut demander plus d'une réponse, ou une réponse dans un certain délai :

- **Plusieurs approbateurs** : le job attend qu'assez de personnes différentes aient approuvé, par exemple 2 sur 3. Un seul rejet suffit à le refuser.
- **Étapes** : un groupe approuve après l'autre, par exemple un chef d'équipe, puis les DBA. Vous êtes sollicité quand votre étape commence.
- **Un délai** : quand personne ne décide à temps, le job est rejeté ou approuvé automatiquement, selon ce que dit le formulaire.

En votre absence, quelqu'un d'autre peut répondre pour vous : voir [Déléguer vos approbations](delegating.html). La façon dont un formulaire définit le reste est décrite dans [Points d'approbation](../../forms/approval.html#approvers-and-stages).

---

## Qui a voté

Depuis la 7.12.0, la page du job liste les **Votes** : qui a approuvé ou rejeté, quand, pour qui s'il s'agissait d'un délégué, et son commentaire. Avec des étapes, elle montre chaque étape et où elle en est.

La sortie du job l'indique aussi, comme `approved by maria, 1 of 2`, et `in Slack` pour un vote donné là. Telegram, et Slack quand il passe par son app, modifient leur message à chaque vote ; Teams et un webhook Slack reçoivent un seul message court quand une étape est décidée.

Les votes survivent au job : ils sont conservés quand il est nettoyé. Un admin, ou toute personne qui peut voir le journal d'audit, les lit tous dans l'API avec `GET /api/v2/approval-votes`.
