---
layout: default
title: "Jako kod"
nav_order: 6
translated_from: a82965520c949836e80abd4f2c8a4b373adfd442
---

# Jako kod
{: .no_toc }

Kanały powiadomień w repozytorium lub w config seed
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Dlaczego jako kod

Kanały zwykle dodaje się ręcznie w **Połączenia > Powiadomienia**. Mogą też znajdować się w plikach: w repozytorium git, przeglądane i wersjonowane jak formularze, albo w config seed, który konfiguruje nową instancję za jednym razem. Zespół, który ma testową i produkcyjną instancję AnsibleForms, może wtedy dać obu te same kanały, każdy wskazujący własny webhook przez zmienną środowiskową.

Sekrety nigdy nie trafiają do tych plików. Adres webhooka to odwołanie `${ENV}`, a hasło lub token to poświadczenie, które kanał wskazuje.

---

## W repozytorium

Repozytorium z typem zastosowania **Powiadomienia** (`use_for_notifications`) trzyma kanały na liście `controller_notifications:`, w dowolnym ze swoich plików YAML. Każdy wpis jest znajdowany po swoim `name`, więc zmiana nazwy tworzy nowy kanał (zobacz [Konfiguracja w git](../repositories/config-as-code.html)).

Jeden przykład na typ:

{% raw %}
```yaml
controller_notifications:
  - name: mail
    type: mail
    credential: smtp-login           # poświadczenie smtp: serwer, port, TLS i login
    from_address: ansibleforms@example.com
    is_active: true                  # kanał pocztowy, przez który aplikacja wysyła własne maile

  - name: m365
    type: mail
    credential: m365-mail            # poświadczenie entraid: poczta przez Microsoft 365
    send_through: graph              # graph (domyślnie) lub smtp
    from_address: noreply@example.com

  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}    # przychodzący webhook Slack

  - name: dba-slack
    type: slack
    delivery: app                    # aplikacja Slack, od wersji 7.12.0
    chat_id: C0123456789             # ID kanału Slack
    token_credential: slack-bot      # poświadczenie api, którego hasłem jest token bota
    app_token_credential: slack-app  # poświadczenie api, którego hasłem jest token aplikacji

  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}    # webhook Workflows w Teams

  - name: ops-telegram
    type: telegram
    chat_id: "-1001234567890"        # czat, grupa lub kanał, na którym publikuje bot
    token_credential: telegram-bot   # poświadczenie api, którego hasłem jest token bota

  - name: itsm
    type: webhook
    url: https://itsm.example.com/api/events
    method: POST
    token_credential: itsm-token     # wysyłany jako token bearer
    payload: '{ "summary": "{{title}}", "detail": "{{text}}", "link": "{{link}}" }'
```
{% endraw %}

Każdy wpis może też zawierać `enabled: false`, aby kanał pozostał wyłączony, oraz `description` z jednym zdaniem o nim. Tylko jeden kanał pocztowy może mieć `is_active`.

---

## W config seed

[Config seed](../seed/) deklaruje te same wpisy w swojej sekcji `notifications:`, pod `items:` (`notification_channels` przed 7.8.0). Kanał zadeklarowany przez seed jest na swojej stronie w aplikacji tylko do odczytu. [Przykład seeda](../seed/example.html) pokazuje cały plik.

```yaml
notifications:
  items:
    - name: ops-teams
      type: teams
      webhook_url: ${SEED_TEAMS_WEBHOOK}
```
