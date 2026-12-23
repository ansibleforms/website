---
layout: default
title: "Als code"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# Als code
{: .no_toc }

De meldingskanalen in een repository of in de config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarom ze als code bewaren

De kanalen worden meestal met de hand toegevoegd onder **Verbindingen > Meldingen**. Ze kunnen ook in bestanden staan: in een git-repository, beoordeeld en geversioneerd zoals de formulieren, of in de config seed, die een nieuwe instantie in één keer inricht. Een team dat een test- en een productie-AnsibleForms draait, kan beide dan dezelfde kanalen geven, elk via een omgevingsvariabele naar zijn eigen webhook wijzend.

Geheimen komen nooit in deze bestanden. Een webhookadres is een `${ENV}`-verwijzing, en een wachtwoord of token is een referentie die het kanaal noemt.

---

## In een repository

Een repository met het gebruikstype **Meldingen** (`use_for_notifications`) houdt de kanalen in een lijst `controller_notifications:`, in een van zijn YAML-bestanden. Elk item wordt gevonden op zijn `name`, dus een hernoemd item maakt een nieuw kanaal (zie [Configuratie in git](../repositories/config-as-code.html)).

Een voorbeeld van elk type:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # een smtp-referentie: server, poort, TLS en aanmelding
    from_address: ansibleforms@example.com
    is_active: true                  # het mailkanaal waarmee de app haar eigen mail verstuurt

  - name: m365
    type: mail
    credential: m365-mail            # een entraid-referentie: mail via Microsoft 365
    send_through: graph              # graph (de standaard) of smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # een inkomende Slack-webhook

  - name: dba-slack
    type: slack
    delivery: app                    # een Slack-app, vanaf 7.12.0
    chat_id: C0123456789             # de ID van het Slack-kanaal
    token_credential: slack-bot      # een api-referentie waarvan het wachtwoord het bot-token is
    app_token_credential: slack-app  # een api-referentie waarvan het wachtwoord het app-token is

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # een Teams Workflows-webhook

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # de chat, groep of het kanaal waarin de bot post
    token_credential: telegram-bot   # een api-referentie waarvan het wachtwoord het bottoken is

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # verstuurd als bearer-token
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Elk item mag ook `enabled: false` zeggen om een kanaal uitgeschakeld te houden, en `description` voor een regel erover. Maar één mailkanaal kan `is_active` zijn.

---

## In de config seed

De [config seed](../seed/) declareert dezelfde items in zijn sectie `notifications:`, onder `items:` (`notification_channels` vóór 7.8.0). Een kanaal dat de seed declareert, is op zijn pagina in de app alleen-lezen. Het [seed-voorbeeld](../seed/example.html) toont het hele bestand.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
