---
layout: default
title: Slack
parent: Canaux de notification
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Un message dans un canal Slack, par un webhook entrant
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Créer le webhook

Slack publie par un webhook entrant d'une app Slack :

1. Sur [api.slack.com/apps](https://api.slack.com/apps), **Create New App** (from scratch) dans votre espace de travail.
2. Sous **Incoming Webhooks**, activez **Activate Incoming Webhooks**.
3. **Add New Webhook to Workspace**, choisissez le canal et autorisez-le.
4. Copiez l'URL du webhook, `https://hooks.slack.com/services/...`.

---

## Le canal

Sous **Connexions > Notifications**, **Ajouter un canal de notification** avec le type **Slack**. Son étape **Webhook** a un champ :

| Champ | Signification |
|---|---|
| Webhook | L'URL du webhook entrant. |

L'adresse est le secret qui permet à quiconque de publier dans le canal : elle est stockée chiffrée et n'est plus jamais affichée une fois enregistrée.

Dans un dépôt ou dans le config seed, le canal est `type: slack` avec `webhook_url: ${SLACK_WEBHOOK}` ; voir [En code](../notifications/as-code.html).

---

## Ce qu'il publie

Un message avec le titre en gras, le texte et des boutons :

| Quoi | Boutons |
|---|---|
| Une [notification de job](../notifications/jobs.html) | Un vers le job |
| Une [demande d'approbation](../notifications/approvals.html) | **Approuver**, **Rejeter** et **Ouvrir le job** (depuis 7.12.0) |
| Une étape décidée | Un court suivi, « Job 42: approved by maria at 10:42 », avec un bouton vers le job (depuis 7.12.0) |

**Approuver** et **Rejeter** ouvrent la boîte de revue du job dans AnsibleForms avec ce choix ; le vote reste un clic là-bas. Sans **URL racine publique**, les messages n'ont pas de boutons.

Un message publié par un webhook entrant ne peut pas non plus être modifié : ce qu'est devenue une approbation arrive dans le suivi.

---

## Tester

**Envoyer un test**, sur la page du canal ou dans son menu de ligne, publie un message de test dans le canal : voir [Tester un canal](testing.html).
