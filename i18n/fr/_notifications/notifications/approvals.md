---
layout: default
title: "Demandes d'approbation"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Demandes d'approbation
{: .no_toc }

Demander une approbation par mail ou chat, décider depuis le message
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Comment ça marche

Quand un job atteint un [point d'approbation](../forms/approval.html), il s'arrête et attend une décision. AnsibleForms envoie alors une demande d'approbation aux personnes qui peuvent décider, par mail, dans un chat, ou les deux. Elles lisent ce que le job veut faire et répondent depuis le message lui-même.

Une modification de base de données de production, par exemple :

1. Ann lance le formulaire ; le job s'arrête à son approbation.
2. L'équipe DBA reçoit un mail et un message dans son canal Teams.
3. Maria touche **Approuver** sur son téléphone, confirme, et le job s'exécute.
4. Le canal Teams reçoit une courte note : « Job 42: approved by maria at 10:42 ».

---

## Qui est sollicité

L'approbation nomme où va sa demande, dans deux listes :

- `notifications` : les adresses mail qui reçoivent le mail d'approbation.
- `channels` : les [canaux de notification](../notification-channels.html) qui la reçoivent sous forme de message.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Quelques détails :

- Un canal mail dans `channels` envoie le mail d'approbation par ce serveur.
- Qui peut décider vient de `roles`, `groups` et `users`, pas de ces listes.
- Envoyer une demande à quelqu'un n'en fait pas un approbateur.

### Avec des étapes

Quand l'approbation a des [étapes](../forms/approval.html), chaque étape sollicite à son début :

- Son titre dit de quelle étape il s'agit : « Production database change: DBAs (stage 2 of 2) ».
- Une étape peut nommer ses propres `notifications` et `channels`.
- Une étape qui n'en nomme aucun utilise ceux de l'approbation.

Le chef d'équipe peut ainsi être sollicité par mail, et les DBA plus tard dans leur propre canal.

---

## Décider depuis le message

Depuis la 7.12.0, chaque demande porte trois boutons :

- **Approuver** : ouvre la revue du job avec Approuver prêt.
- **Rejeter** : ouvre la revue du job avec Rejeter prêt.
- **Ouvrir la tâche** : ouvre la page du job.

Où ils apparaissent :

- **Mail, Microsoft Teams et Slack** : sous forme de boutons.
- **Telegram** : sous forme de liens dans le texte.
- **Webhook** : sous forme de {% raw %}`{{approveLink}}`{% endraw %} et {% raw %}`{{rejectLink}}`{% endraw %}, pour son contenu.

Approuver et Rejeter mènent à AnsibleForms, où l'approbateur confirme d'un clic. Une personne non connectée se connecte d'abord, authentification unique comprise, et arrive sur la même boîte de dialogue. Avec une [app Slack](../notification-channels/slack.html#voting-from-slack), les approbateurs votent plutôt dans Slack même.

### Pourquoi un lien est sûr

- Le lien ne décide rien à lui seul : l'approbateur confirme encore.
- Le vote est vérifié comme tout autre, donc seul un approbateur de cette étape peut le donner.
- Un scanner de mail ou un aperçu de chat qui ouvre le lien ne change rien.
- Un lien d'une étape terminée dit que l'approbation est déjà décidée.

Un lien ressemble à `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Ce dont les liens ont besoin

Les liens sont construits à partir de l'adresse de l'application elle-même, l'**URL racine publique** sous **Système > Général**, dans l'onglet **Serveur** (voir [Reverse proxy](../production/reverse-proxy.html)). Sans elle, aucun mail d'approbation n'est envoyé, et les demandes dans Teams, Telegram et Slack ne portent aucun lien. Seule une [app Slack](../notification-channels/slack.html#voting-from-slack) garde ses boutons Approuver et Rejeter, qui votent dans Slack.

---

## Une fois une étape décidée

Depuis la 7.12.0, les canaux apprennent aussi comment chaque étape s'est terminée, si bien que personne n'ouvre une demande à laquelle quelqu'un d'autre a déjà répondu.

- **Microsoft Teams et Slack** : un court suivi quand l'étape se termine.
- **Telegram** : son message est modifié à chaque vote, et perd ses liens à la fin.
- **App Slack** : son message est modifié à chaque vote, et perd ses boutons à la fin.
- **Mail et webhooks** : rien de plus après la demande.

Un suivi dit comment l'étape s'est terminée et qui a décidé :

- « Job 42: approved by maria at 10:42 »
- « Job 42: rejected by tom at 11:05 »
- de même pour une étape expirée, interrompue, ou dont le job a été supprimé.

Il arrive une fois par étape, quel que soit le nombre de votants, si bien qu'une étape qui demande trois approbations n'inonde pas le canal. Les heures sont dans le fuseau de l'application (**Paramètres > Apparence > Valeurs par défaut**). Le vote d'un délégué dit pour qui : « approved by john, for ldap/maria » (voir [Délégation](../forms/approval.html)).
