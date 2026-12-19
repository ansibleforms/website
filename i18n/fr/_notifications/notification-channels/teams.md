---
layout: default
title: Microsoft Teams
parent: Canaux de notification
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

Une carte dans un canal Teams, par un webhook Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## À quoi il sert

Un canal Microsoft Teams publie des cartes dans un canal d'une équipe, par exemple le canal Général de l'équipe d'exploitation : un patch nocturne qui a échoué, ou une demande d'approbation avec des boutons. AnsibleForms publie par un webhook Workflows, une adresse secrète que Teams vous donne pour ce canal, si bien que Teams n'a jamais besoin de joindre AnsibleForms.

---

## Créer le webhook dans Teams

Le webhook est un workflow du canal :

1. Dans Teams, sur le canal, ouvrez **...** et choisissez **Workflows**.
2. Choisissez **Post to a channel when a webhook request is received**, donnez-lui un nom, et confirmez l'équipe et le canal.
3. Copiez l'URL que le workflow affiche une fois créé.

Chaque canal Teams a besoin de son propre workflow : pour deux canaux, ajoutez deux workflows et deux canaux dans AnsibleForms.

---

## L'ajouter

Sous **Connexions > Notifications**, **Ajouter un canal de notification**, donnez-lui un nom comme `ops-teams`, et choisissez le type **Microsoft Teams**. L'étape **Webhook** demande une seule chose, le **Webhook** : collez l'URL que vous avez copiée.

Quiconque a cette adresse peut publier dans votre canal, donc AnsibleForms la traite comme un secret : elle est stockée chiffrée et n'est plus jamais affichée une fois enregistrée. Pour la changer, collez-en une nouvelle.

---

## Ce qu'il publie

Chaque message est une Adaptive Card avec son titre en gras, son texte, et des boutons en dessous :

- Une [notification de job](../notifications/jobs.html) a un bouton, vers le job.
- Une [demande d'approbation](../notifications/approvals.html) a, depuis la 7.12.0, **Approuver**, **Rejeter** et **Ouvrir la tâche**. Approuver et Rejeter ouvrent la revue du job dans AnsibleForms avec ce choix prêt ; l'approbateur confirme encore là-bas, après s'être connecté si besoin. Teams ne peut pas recueillir un vote dans la carte elle-même sans un bot que Microsoft appelle sur une adresse publique, ce dont AnsibleForms n'a pas besoin.
- Quand une étape d'approbation est décidée, une courte carte de suivi arrive, comme « Job 42: approved by maria at 10:42 », avec un bouton vers le job (depuis la 7.12.0). Une carte publiée ne peut plus être modifiée, c'est donc par le suivi que le canal apprend le résultat.

Sans **URL racine publique** (**Système > Général**, onglet **Serveur**), les cartes n'ont pas de boutons, faute d'adresse vers laquelle pointer.

---

## En code

Dans un dépôt ou dans le seed de configuration, le webhook vient d'une variable d'environnement, si bien qu'il n'est jamais dans git :

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Voir [En code](../notifications/as-code.html).

---

## Tester

**Envoyer un test**, sur la page du canal ou dans son menu de ligne, publie une carte de test dans le canal Teams. Le test utilise le canal tel qu'il est enregistré, donc enregistrez d'abord vos modifications, et il fonctionne sur un canal désactivé. En cas d'échec, la boîte de dialogue dit pourquoi.
