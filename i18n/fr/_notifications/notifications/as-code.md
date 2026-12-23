---
layout: default
title: "En code"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# En code
{: .no_toc }

Les canaux dans un dépôt ou dans le seed de configuration
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Pourquoi les garder en code

Les canaux sont d'habitude ajoutés à la main sous **Connexions > Notifications**. Ils peuvent aussi vivre dans des fichiers : dans un dépôt git, revus et versionnés comme les formulaires, ou dans le seed de configuration, qui met en place une nouvelle instance d'un seul coup. Une équipe qui fait tourner un AnsibleForms de test et un de production peut alors donner aux deux les mêmes canaux, chacun pointant vers son propre webhook par une variable d'environnement.

Les secrets ne vont jamais dans ces fichiers. Une adresse de webhook est une référence `${ENV}`, et un mot de passe ou un jeton est un identifiant que le canal nomme.

---

## Dans un dépôt

Un dépôt avec le type d'usage **Notifications** (`use_for_notifications`) garde les canaux dans une liste `controller_notifications:`, dans n'importe lequel de ses fichiers YAML. Chaque entrée est trouvée par son `name`, donc en renommer une crée un nouveau canal (voir [Configuration dans git](../repositories/config-as-code.html)).

Un exemple par type :

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # un identifiant smtp : serveur, port, TLS et accès
    from_address: ansibleforms@example.com
    is_active: true                  # le canal mail avec lequel l'application envoie ses propres mails

  - name: m365
    type: mail
    credential: m365-mail            # un identifiant entraid : mail via Microsoft 365
    send_through: graph              # graph (par défaut) ou smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # un webhook entrant Slack

  - name: dba-slack
    type: slack
    delivery: app                    # une app Slack, depuis la 7.12.0
    chat_id: C0123456789             # l'ID du canal Slack
    token_credential: slack-bot      # un identifiant api dont le mot de passe est le jeton du bot
    app_token_credential: slack-app  # un identifiant api dont le mot de passe est le jeton d'app

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # un webhook Workflows Teams

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # le chat, le groupe ou le canal où le bot publie
    token_credential: telegram-bot   # un identifiant api dont le mot de passe est le jeton du bot

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # envoyé comme jeton bearer
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Chaque entrée peut aussi indiquer `enabled: false` pour garder un canal désactivé, et `description` pour une ligne à son sujet. Un seul canal mail peut être `is_active`.

---

## Dans le seed de configuration

Le [seed de configuration](../seed/) déclare les mêmes entrées dans sa section `notifications:`, sous `items:` (`notification_channels` avant la 7.8.0). Un canal que le seed déclare est en lecture seule sur sa page dans l'application. L'[exemple de seed](../seed/example.html) montre le fichier complet.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
