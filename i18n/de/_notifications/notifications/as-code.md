---
layout: default
title: "Als Code"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# Als Code
{: .no_toc }

Die Benachrichtigungskanäle in einem Repository oder im Config-Seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Warum als Code

Die Kanäle werden meist von Hand unter **Verbindungen > Benachrichtigungen** angelegt. Sie können auch in Dateien liegen: in einem git-Repository, geprüft und versioniert wie die Formulare, oder im Config-Seed, der eine neue Instanz in einem Zug einrichtet. Ein Team mit einer Test- und einer Produktionsinstanz von AnsibleForms kann beiden dann dieselben Kanäle geben, jeder über eine Umgebungsvariable mit seinem eigenen Webhook.

Geheimnisse kommen nie in diese Dateien. Eine Webhook-Adresse ist ein `${ENV}`-Verweis, und ein Passwort oder Token sind Anmeldedaten, die der Kanal nennt.

---

## In einem Repository

Ein Repository mit dem Nutzungstyp **Benachrichtigungen** (`use_for_notifications`) hält die Kanäle in einer Liste `controller_notifications:` in einer beliebigen seiner YAML-Dateien. Jeder Eintrag wird über seinen `name` gefunden, also macht ein Umbenennen einen neuen Kanal (siehe [Konfiguration als Code](../repositories/config-as-code.html)).

Ein Beispiel je Typ:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # smtp-Anmeldedaten: Server, Port, TLS und Anmeldung
    from_address: ansibleforms@example.com
    is_active: true                  # der Mailkanal, mit dem die App ihre eigenen Mails sendet

  - name: m365
    type: mail
    credential: m365-mail            # entraid-Anmeldedaten: Mail über Microsoft 365
    send_through: graph              # graph (der Standard) oder smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # ein eingehender Slack-Webhook

  - name: dba-slack
    type: slack
    delivery: app                    # eine Slack-App, ab 7.12.0
    chat_id: C0123456789             # die ID des Slack-Kanals
    token_credential: slack-bot      # api-Anmeldedaten, deren Passwort das Bot-Token ist
    app_token_credential: slack-app  # api-Anmeldedaten, deren Passwort das App-Token ist

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # ein Teams-Workflows-Webhook

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # der Chat, die Gruppe oder der Kanal, in den der Bot postet
    token_credential: telegram-bot   # api-Anmeldedaten, deren Passwort das Bot-Token ist

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # als Bearer-Token gesendet
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Jeder Eintrag kann auch `enabled: false` angeben, um einen Kanal ausgeschaltet zu lassen, und `description` für eine Zeile dazu. Nur ein Mailkanal kann `is_active` sein.

---

## Im Config-Seed

Der [Config-Seed](../seed/) deklariert dieselben Einträge in seinem Abschnitt `notifications:`, unter `items:` (`notification_channels` vor 7.8.0). Ein Kanal, den der Seed deklariert, ist auf seiner Seite in der App schreibgeschützt. Das [Seed-Beispiel](../seed/example.html) zeigt die ganze Datei.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
