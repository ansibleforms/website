---
layout: default
title: Notifiche dei job
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 3d9a2cbe6c19b1cc023a11194db461216b4162ba
---

# Notifiche dei job
{: .no_toc }

Una mail o un messaggio quando un job termina o gli succede qualcosa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A cosa servono

Un modulo può far sapere alle persone come vanno i suoi job. Un modulo di patch notturne, per esempio, può restare in silenzio quando tutto va bene e pubblicare nel canale Teams del team operativo, e mandargli una mail, appena un'esecuzione fallisce. Tutto si imposta nelle `notifications` del modulo, così ogni modulo decide da sé chi viene informato e quando.

```yaml
notifications:
  recipients:
    - ops@example.com
  channels:
    - ops-teams
  onStatus:
    - failed
```

---

## Chi viene informato

I `recipients` sono indirizzi mail: ognuno riceve una mail. I `channels` sono i nomi dei [canali di notifica](../notification-channels.html) che un admin ha aggiunto in **Connessioni > Notifiche**: Slack, Microsoft Teams, Telegram o un webhook, ognuno dei quali riceve un breve messaggio che indica il modulo, il job e cosa è successo, con un link al job. Un modulo ha bisogno di uno dei due, o di entrambi.

Anche un canale mail può essere indicato in `channels`. La mail ai `recipients` passa allora per quel server invece che per quello predefinito, il che si addice a un modulo le cui mail devono uscire da un relay particolare.

---

## Quando viene inviato

Due liste dicono quando, e un modulo ha bisogno di almeno una delle due.

`onStatus` scatta quando un job termina:

- `success`, `failed` o `aborted`, l'esito del job;
- `warning`, un job che è terminato ma [richiede attenzione](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (dalla 7.12.0), un job terminato in success, warning o failed che ha cambiato qualcosa su un host; il messaggio indica gli host che ha cambiato;
- `any`, ogni conclusione.

`onEvent` scatta quando succede qualcosa a un job lungo il percorso:

- `launch` e `relaunch`, quando parte o riparte;
- `approve` e `reject`, quando la sua approvazione viene decisa, e `timeout`, quando l'ha decisa il timeout dell'approvazione;
- `delete`, quando il job viene eliminato;
- `any`, ognuno di questi.

Un modulo che vuole sapere di ogni decisione sulle sue approvazioni, e dei fallimenti, combina le due:

```yaml
notifications:
  channels:
    - ops-teams
  onStatus:
    - failed
  onEvent:
    - approve
    - reject
```

---

## Quando un messaggio non può partire

Un nome di canale che non esiste, o un canale chat o webhook disattivato, viene saltato, e il log del server lo dice. Un canale mail disattivato non viene saltato: la mail passa invece per il canale mail predefinito, e anche questo il log lo dice. Un messaggio che non si può inviare viene scritto nel log e non fa mai fallire il job.

Le mail sono costruite da template HTML che puoi sostituire con i tuoi: vedi [Template delle mail](#mail-templates).

---

## Template delle mail

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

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
