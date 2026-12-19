---
layout: default
title: Jobmeldingen
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: fe3bb864535233b6019020c62a6429856cc7a25c
---

# Jobmeldingen
{: .no_toc }

Een mail of kanaalbericht als een job eindigt of er iets met hem gebeurt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wie en wanneer

De `notifications` van een formulier bepalen wie over zijn jobs hoort, en wanneer:

- **Wie**: `recipients`, e-mailadressen, en `channels`, de namen van [meldingskanalen](../notification-channels.html) (mail, Slack, Microsoft Teams, Telegram, een webhook). Minstens een van de twee is verplicht.
- **Wanneer**: `onStatus`, wanneer een job eindigt (`success`, `failed`, `aborted`, `warning` - een job die [aandacht vraagt](../jobs/statuses.html#a-job-that-needs-attention) -, of `any`), en `onEvent`, wanneer er iets met een job gebeurt (`launch`, `relaunch`, `delete`, `approve`, `reject` of `any`).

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

## Hoe de kanalen gebruikt worden

Een formulier noemt zijn kanalen bij naam, hier en in zijn [goedkeuring](approvals.html):

- De chat- en webhookkanalen krijgen een kort bericht (het formulier, de job, wat er gebeurde) met een link naar de job.
- Een **mail**kanaal in de lijst stuurt de gewone mail naar `recipients` via die server in plaats van de standaardserver.
- Een naam die niet bestaat, of een chat- of webhookkanaal dat uit staat, wordt overgeslagen en de log meldt het.
- Een **mail**kanaal dat uit staat wordt niet overgeslagen: de mail gaat via het standaard mailkanaal, en de log meldt het.

Een melding die niet verstuurd kan worden, wordt in de log geschreven; ze laat de job nooit mislukken.

---

## Attributen

De attributen van het object `notifications`:

<table>
  <thead>
    <tr>
      <th>Attribuut</th>
      <th>Opmerkingen</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / verplicht</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / uniek</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">toegevoegd in versie {{var.version}}</span>{% endif %}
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
          <strong>Keuzes:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (standaard)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Standaard:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Voorbeelden

Voorbeelden van meldingen, in YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}De definitie, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
