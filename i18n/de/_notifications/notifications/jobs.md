---
layout: default
title: Job-Benachrichtigungen
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: fe3bb864535233b6019020c62a6429856cc7a25c
---

# Job-Benachrichtigungen
{: .no_toc }

Eine Mail oder Kanalnachricht, wenn ein Job endet oder etwas geschieht
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wer und wann

Die `notifications` eines Formulars legen fest, wer über seine Jobs informiert wird und wann:

- **Wer**: `recipients`, E-Mail-Adressen, und `channels`, die Namen von [Benachrichtigungskanälen](../notification-channels.html) (Mail, Slack, Microsoft Teams, Telegram, ein Webhook). Mindestens eines der beiden ist erforderlich.
- **Wann**: `onStatus`, wenn ein Job endet (`success`, `failed`, `aborted`, `warning` - ein Job, der [Aufmerksamkeit erfordert](../jobs/statuses.html#a-job-that-needs-attention) - oder `any`), und `onEvent`, wenn etwas mit einem Job geschieht (`launch`, `relaunch`, `delete`, `approve`, `reject` oder `any`).

```yaml
notifications:
  recipients:
    - ops@example.com
  channels:
    - ops-teams
  onStatus:
    - failed
  onEvent:
    - approve
    - reject
```

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Wie die Kanäle verwendet werden

Ein Formular nennt seine Kanäle über ihren Namen, hier und in seiner [Genehmigung](approvals.html):

- Die Chat- und Webhook-Kanäle erhalten eine kurze Nachricht (das Formular, der Job, was passiert ist) mit einem Link zum Job.
- Ein **Mail**-Kanal in der Liste sendet die übliche Mail an `recipients` über diesen Server statt über den Standardserver.
- Ein Name, der nicht existiert, oder ein ausgeschalteter Chat- oder Webhook-Kanal wird übersprungen, und das Protokoll vermerkt es.
- Ein ausgeschalteter **Mail**-Kanal wird nicht übersprungen: Die Mail geht stattdessen über den Standard-Mail-Kanal, und das Protokoll vermerkt es.

Eine Benachrichtigung, die nicht gesendet werden kann, wird ins Protokoll geschrieben; sie lässt den Job nie fehlschlagen.

---

## Attribute

Die Attribute des Objekts `notifications`:

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Kommentare</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / erforderlich</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / eindeutig</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">hinzugefügt in Version {{var.version}}</span>{% endif %}
      </td>
      <td>
        <p>
          <strong>{{var.short}}</strong><br>
          {% if var.allowed != nil %}
          <span class="af-type">{{ var.allowed }}</span>
          {% endif %}
        </p>
        <p>
          {{ var.description | markdownify }}
        </p>
        {% if var.choices.size > 0 %}
        <div>
          <strong>Auswahlmöglichkeiten:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (Standard)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Standard:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Beispiele

Beispiele für Benachrichtigungen, in YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}Die Definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
