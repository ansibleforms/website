---
layout: default
title: Microsoft Teams
parent: Canaux de notification
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Une carte dans un canal Teams, par un webhook Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Créer le webhook

Teams publie par un webhook Workflows du canal :

1. Dans Teams, sur le canal, ouvrez **...** > **Workflows**.
2. Choisissez **Post to a channel when a webhook request is received**, nommez-le, et confirmez l'équipe et le canal.
3. Copiez l'URL que le workflow affiche une fois créé.

---

## Le canal

Sous **Connexions > Notifications**, **Ajouter un canal de notification** avec le type **Microsoft Teams**. Son étape **Webhook** a un champ :

| Champ | Signification |
|---|---|
| Webhook | L'URL du webhook Workflows. |

L'adresse est le secret qui permet à quiconque de publier dans le canal : elle est stockée chiffrée et n'est plus jamais affichée une fois enregistrée.

Dans un dépôt ou dans le config seed, le canal est `type: teams` avec `webhook_url: ${TEAMS_WEBHOOK}` ; voir [En code](../notifications/as-code.html).

---

## Ce qu'il publie

Une Adaptive Card avec le titre en gras, le texte et des boutons :

| Quoi | Boutons |
|---|---|
| Une [notification de job](../notifications/jobs.html) | Un vers le job |
| Une [demande d'approbation](../notifications/approvals.html) | **Approuver**, **Rejeter** et **Ouvrir le job** (depuis 7.12.0) |
| Une étape décidée | Un court suivi, « Job 42: approved by maria at 10:42 », avec un bouton vers le job (depuis 7.12.0) |

**Approuver** et **Rejeter** ouvrent la boîte de revue du job dans AnsibleForms avec ce choix ; le vote reste un clic là-bas. Sans **URL racine publique**, les messages n'ont pas de boutons.

Une carte publiée ne peut plus être modifiée : ce qu'est devenue une approbation arrive dans le suivi.

---

## Tester

**Envoyer un test**, sur la page du canal ou dans son menu de ligne, publie un message de test dans le canal : voir [Tester un canal](testing.html).
