---
layout: default
title: Notifiche dei job
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: fe3bb864535233b6019020c62a6429856cc7a25c
---

# Notifiche dei job
{: .no_toc }

Una mail o un messaggio di canale quando un job finisce o cambia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Chi e quando

Le `notifications` di un modulo indicano chi viene informato dei suoi job, e quando:

- **Chi**: `recipients`, indirizzi email, e `channels`, i nomi dei [canali di notifica](../notification-channels.html) (mail, Slack, Microsoft Teams, Telegram, un webhook). È obbligatorio almeno uno dei due.
- **Quando**: `onStatus`, quando un job termina (`success`, `failed`, `aborted`, `warning` - un job che [richiede attenzione](../jobs/statuses.html#a-job-that-needs-attention) - o `any`), e `onEvent`, quando succede qualcosa a un job (`launch`, `relaunch`, `delete`, `approve`, `reject` o `any`).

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

## Come vengono usati i canali

Un form nomina i suoi canali per nome, qui e nella sua [approvazione](approvals.html):

- I canali di chat e webhook ricevono un breve messaggio (il form, il job, cosa è successo) con un link al job.
- Un canale **mail** nella lista invia la solita mail ai `recipients` tramite quel server invece di quello predefinito.
- Un nome che non esiste, o un canale di chat o webhook disattivato, viene saltato e il log lo dice.
- Un canale **mail** disattivato non viene saltato: la mail passa dal canale mail predefinito, e il log lo dice.

Una notifica che non può essere inviata viene scritta nel log; non fa mai fallire il job.

---

## Attributi

Gli attributi dell'oggetto `notifications`:

<table>
  <thead>
    <tr>
      <th>Attributo</th>
      <th>Commenti</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obbligatorio</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / univoco</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">aggiunto nella versione {{var.version}}</span>{% endif %}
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
          <strong>Scelte:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predefinito)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Predefinito:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Esempi

Esempi di notifiche, in YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definizione, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
