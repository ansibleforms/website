---
layout: default
title: "Webhook"
parent: "Canaux"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Une requête JSON vers tout endpoint HTTP, construite d'un modèle
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## À quoi il sert

Un canal webhook envoie une requête JSON vers n'importe quelle adresse web : un outil de tickets, un chat qui n'est ni Slack ni Teams, ou un script à vous. Vous décidez de la forme du JSON avec un modèle, si bien que le côté qui reçoit obtient les champs qu'il attend. Un formulaire de patch nocturne peut ouvrir un ticket dans votre service desk quand son passage échoue, en nommant un canal webhook dans ses notifications.

---

## L'ajouter

Sous **Connexions > Notifications**, **Ajouter un canal de notification**, donnez-lui un nom comme `servicedesk`, et choisissez le type **Webhook**. Trois étapes suivent :

- **Identifiants** : le **Jeton bearer**, un identifiant **api** de [Connexions > Identifiants](../credentials.html) dont le mot de passe est envoyé sous la forme `Authorization: Bearer <password>`. Laissez-le vide quand l'endpoint n'a besoin d'aucun jeton.
- **Point de terminaison** : l'**Url** vers laquelle part la requête, la **Méthode**, `POST` par défaut ou `PUT`, et **Vérifier le certificat TLS**, activé par défaut. Ne désactivez la vérification que pour un endpoint avec un certificat auto-signé.
- **Contenu** : des **En-têtes** supplémentaires sous forme d'objet JSON, comme `{ "X-Source": "ansibleforms" }`, et le **Contenu**, le modèle JSON du corps. Laissez le contenu vide pour envoyer celui par défaut montré ci-dessous.

L'endpoint a 10 secondes pour répondre avec un statut de succès ; sinon, le journal indique la raison de l'échec, et la requête n'est pas renvoyée.

---

## Le modèle

{% raw %}
Le contenu est du JSON avec des espaces réservés entre doubles accolades, remplis pour chaque message :

- `{{title}}` et `{{text}}` : le titre et le texte de la notification.
- `{{status}}` et `{{event}}` : le statut du job, comme `failed`, et l'événement, comme `approval`.
- `{{statusMessage}}` : pourquoi le job [requiert une attention](../jobs/statuses.html#a-job-that-needs-attention) quand son statut est `warning` ; vide sinon (depuis la 7.8.0).
- `{{jobId}}`, `{{form}}` et `{{user}}` : l'id du job, son formulaire et l'utilisateur qui l'a lancé.
- `{{link}}` : le lien vers le job.
- `{{approveLink}}` et `{{rejectLink}}` : pour une demande d'approbation, les [liens Approuver et Rejeter](../notifications/approvals.html#deciding-from-the-message) ; vides sinon (depuis la 7.12.0).

Un espace réservé qui constitue une chaîne JSON entière, comme `"{{text}}"`, est remplacé par la valeur au format JSON. À l'intérieur d'une chaîne plus longue, son texte est échappé pour JSON. Un espace réservé que l'application ne connaît pas est laissé tel quel. Un contenu vide envoie ce modèle :

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## En code

Dans un dépôt ou dans le seed de configuration, le canal nomme son identifiant :

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Voir [En code](../notifications/as-code.html).

---

## Tester

**Envoyer un test**, sur la page du canal ou dans son menu de ligne, envoie une requête de test à l'endpoint. Le test utilise le canal tel qu'il est enregistré, donc enregistrez d'abord vos modifications, et il fonctionne sur un canal désactivé. En cas d'échec, la boîte de dialogue dit pourquoi.
