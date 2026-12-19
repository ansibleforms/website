---
layout: default
title: Telegram
parent: Canaux de notification
nav_order: 3
translated_from: e5901e558d29fbb2fcd9d548dc4babcfe7c96fdd
---

# Telegram
{: .no_toc }

Un message d'un bot dans un chat, un groupe ou un canal Telegram
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## À quoi il sert

Un canal Telegram fait publier un bot à vous dans un chat, un groupe ou un canal Telegram, par exemple le groupe d'astreinte : un patch nocturne qui a échoué, ou une demande d'approbation avec ses liens. AnsibleForms appelle la Bot API de Telegram ; Telegram n'a jamais besoin de joindre AnsibleForms.

---

## Ce qu'il faut d'abord

Un bot et l'id du chat dans lequel il publie :

1. Dans Telegram, écrivez à **@BotFather**, envoyez `/newbot` et répondez à ses questions. Il répond avec le jeton du bot, comme `123456789:AAE...`.
2. Ajoutez le bot au groupe ou au canal dans lequel il doit publier. Dans un canal, faites-en un admin autorisé à publier des messages.
3. Trouvez l'id du chat : envoyez un message dans le groupe, puis ouvrez `https://api.telegram.org/bot<token>/getUpdates` dans un navigateur et lisez `chat.id` dans la réponse. L'id d'un groupe ou d'un canal est un nombre négatif, comme `-1001234567890`.

Dans AnsibleForms, gardez le jeton dans un identifiant : sous [Connexions > Identifiants](../credentials.html), créez un identifiant **api** dont le mot de passe est le jeton du bot.

---

## L'ajouter

Sous **Connexions > Notifications**, **Ajouter un canal de notification**, donnez-lui un nom comme `oncall-telegram`, et choisissez le type **Telegram**. Deux étapes suivent :

- **Identifiants** : le **Jeton du bot**, l'identifiant api que vous avez créé.
- **Bot** : l'**Id du chat** dans lequel le bot publie, et l'**Adresse de l'API Bot**, que vous laissez vide sauf si vous avez votre propre serveur Bot API ; vide signifie `api.telegram.org`.

---

## Ce qu'il publie

Chaque message a son titre en gras, son texte, et des liens en dessous :

- Une [notification de job](../notifications/jobs.html) a un lien vers le job.
- Une [demande d'approbation](../notifications/approvals.html) a, depuis la 7.12.0, **Approuver**, **Rejeter** et **Ouvrir la tâche** comme liens dans le texte. Approuver et Rejeter ouvrent la revue du job dans AnsibleForms avec ce choix prêt ; l'approbateur confirme encore là-bas. Ce sont des liens plutôt que des boutons parce que Telegram refuse les boutons vers des adresses qu'il juge invalides, comme un nom d'intranet, et rejetterait tout le message.
- Contrairement à Slack et Teams, un message Telegram peut être modifié : depuis la 7.12.0, la demande d'approbation elle-même est mise à jour à chaque vote, comme « Approved by maria at 10:42. 1 of 2 approvals. », et perd ses liens Approuver et Rejeter une fois l'étape décidée.

Sans **URL racine publique** (**Système > Général**, onglet **Serveur**), les messages n'ont pas de liens.

---

## En code

Dans un dépôt ou dans le seed de configuration, le canal nomme son identifiant :

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Voir [En code](../notifications/as-code.html).

---

## Tester

**Envoyer un test**, sur la page du canal ou dans son menu de ligne, fait publier au bot un message de test dans le chat. Le test utilise le canal tel qu'il est enregistré, donc enregistrez d'abord vos modifications, et il fonctionne sur un canal désactivé. En cas d'échec, la boîte de dialogue dit pourquoi.
