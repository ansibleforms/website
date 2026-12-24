---
layout: default
title: "Slack"
parent: "Canaux"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: bfe1e7a09fb89a8eabaa7c04bcea1c40e961a4b7
---

# Slack
{: .no_toc }

Un message dans un canal Slack, par un webhook entrant
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## À quoi il sert

Un canal Slack publie des messages dans un canal de votre espace de travail Slack, par exemple `#ops` : un patch nocturne qui a échoué, ou une demande d'approbation que l'équipe peut traiter depuis son téléphone. AnsibleForms publie par un webhook entrant, une adresse secrète que Slack vous donne pour ce canal, si bien que Slack n'a jamais besoin de joindre AnsibleForms.

Il publie de l'une de deux façons, sa **Livraison**. Un **Webhook entrant** est le plus simple : ses boutons Approuver et Rejeter ouvrent AnsibleForms, où l'approbateur confirme. Une **App Slack**, depuis la 7.12.0, permet aux approbateurs de voter dans Slack même, comme l'explique [Voter depuis Slack](#voting-from-slack).

---

## Créer le webhook dans Slack

Un webhook entrant appartient à une app Slack, que vous créez une fois pour votre espace de travail :

1. Sur [api.slack.com/apps](https://api.slack.com/apps), choisissez **Create New App**, puis **From scratch**, et choisissez votre espace de travail.
2. Sous **Incoming Webhooks**, activez **Activate Incoming Webhooks**.
3. Choisissez **Add New Webhook to Workspace**, choisissez le canal, comme `#ops`, et autorisez-le.
4. Copiez l'URL du webhook. Elle commence par `https://hooks.slack.com/services/`.

Chaque canal Slack a besoin de son propre webhook : pour `#ops` et `#dba-approvals`, ajoutez deux webhooks et deux canaux dans AnsibleForms.

---

## L'ajouter

Sous **Connexions > Notifications**, **Ajouter un canal de notification**, donnez-lui un nom comme `ops-slack`, et choisissez le type **Slack**. À l'étape **Livraison** (depuis la 7.12.0), gardez **Webhook entrant**. L'étape **Webhook** demande une seule chose, le **Webhook** : collez l'URL que vous avez copiée.

Quiconque a cette adresse peut publier dans votre canal, donc AnsibleForms la traite comme un secret : elle est stockée chiffrée et n'est plus jamais affichée une fois enregistrée. Pour la changer, collez-en une nouvelle.

---

## Ce qu'il publie

Chaque message a son titre en gras, son texte, et des boutons en dessous :

- Une [notification de job](../notifications/jobs.html) a un bouton, vers le job.
- Une [demande d'approbation](../notifications/approvals.html) a, depuis la 7.12.0, **Approuver**, **Rejeter** et **Ouvrir la tâche**. Approuver et Rejeter ouvrent la revue du job dans AnsibleForms avec ce choix prêt ; l'approbateur confirme encore là-bas, après s'être connecté si besoin.
- Quand une étape d'approbation est décidée, un court suivi arrive, comme « Job 42: approved by maria at 10:42 », avec un bouton vers le job (depuis la 7.12.0). Un message publié par un webhook ne peut plus être modifié ensuite, c'est donc par le suivi que le canal apprend le résultat.

Sans **URL racine publique** (**Système > Général**, onglet **Serveur**), les messages n'ont pas de boutons, faute d'adresse vers laquelle pointer. Seuls restent les boutons Approuver et Rejeter d'une app Slack, car ils votent dans Slack même.

---

## En code

Dans un dépôt ou dans le seed de configuration, le webhook vient d'une variable d'environnement, si bien qu'il n'est jamais dans git :

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Voir [En code](../notifications/as-code.html).

---

## Tester

**Envoyer un test**, sur la page du canal ou dans son menu de ligne, publie un message de test dans le canal Slack. Le test utilise le canal tel qu'il est enregistré, donc enregistrez d'abord vos modifications, et il fonctionne sur un canal désactivé. En cas d'échec, la boîte de dialogue dit pourquoi.

---

## Voter depuis Slack

Depuis la 7.12.0, un canal Slack peut publier par une app Slack au lieu d'un webhook. Ses demandes d'approbation portent alors des boutons **Approuver** et **Rejeter** qui votent dans Slack même, après que Slack a demandé à l'approbateur de confirmer. Le message est modifié à chaque vote, comme « Approved by maria at 10:42. 1 of 2 approvals. », et perd ses boutons une fois l'étape décidée.

Rien sur internet n'a besoin de joindre AnsibleForms. AnsibleForms ouvre lui-même une connexion vers Slack (Slack l'appelle Socket Mode), et les clics reviennent par elle.

### Créer l'app Slack

1. Sur [api.slack.com/apps](https://api.slack.com/apps), choisissez **Create New App**, puis **From an app manifest**, et choisissez votre espace de travail.
2. Collez le manifeste ci-dessous et créez l'app.
3. Sous **Basic Information**, créez un **App-Level Token** avec le scope `connections:write`. Il commence par `xapp-`.
4. Sous **Install App**, installez-la dans votre espace de travail et copiez le **Bot User OAuth Token**. Il commence par `xoxb-`.
5. Dans le canal Slack, invitez le bot avec `/invite @AnsibleForms`, puis copiez l'ID du canal en bas de ses détails, comme `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Créez une app Slack par instance AnsibleForms. Slack remet chaque clic à une seule connexion d'une app, donc une instance de test et une de production qui partagent une app manqueraient chacune des clics.

### L'ajouter dans AnsibleForms

Gardez d'abord chaque jeton dans un identifiant de type **api** sous **Connexions > Identifiants**, le jeton comme mot de passe : un pour le jeton du bot, un pour le jeton d'app. Ajoutez ensuite le canal avec le type **Slack** et la livraison **App Slack**. Il demande l'identifiant **Jeton du bot** et l'identifiant **Jeton d'app**, puis l'**ID du canal**.

Une fois enregistré, la page du canal affiche sa **Connexion** : connecté, ou pourquoi pas. **Envoyer un test** vérifie les deux jetons et publie un message de test, si bien qu'un bot qui n'a pas été invité dans le canal se voit aussitôt.

### Qui vote

La personne qui clique est l'utilisateur AnsibleForms qui a la même adresse mail que son compte Slack : un utilisateur local, ou un utilisateur d'un annuaire ou de l'authentification unique qui s'est déjà connecté à AnsibleForms. Son vote compte comme un vote donné dans l'application : les approbateurs de l'approbation, les délégations, le nombre d'approbations requises et la règle selon laquelle un demandeur n'approuve pas son propre job s'appliquent tous. La sortie du job l'indique, comme « approved by maria, in Slack ».

Quand un clic ne peut pas compter, seule la personne qui a cliqué voit pourquoi dans Slack : son adresse mail ne correspond à aucun utilisateur, plusieurs utilisateurs ont cette adresse, elle n'est pas approbatrice de cette étape, ou l'étape est déjà décidée.

### En code

Un canal à app Slack nomme ses deux identifiants, déclarés ici à côté de lui, avec les jetons dans des variables d'environnement :

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Un canal d'app Slack appelle `https://slack.com/api`. Pour un autre Slack, comme GovSlack, définissez-y `api_url` avec l'adresse de son API Web : ce réglage n'a pas de champ dans l'application.
