---
layout: default
title: Notifications de jobs
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: fe3bb864535233b6019020c62a6429856cc7a25c
---

# Notifications de jobs
{: .no_toc }

Un mail ou un message de canal quand un job se termine ou change
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Qui et quand

Les `notifications` d'un formulaire indiquent qui est informé de ses jobs, et quand :

- **Qui** : `recipients`, des adresses e-mail, et `channels`, les noms de [canaux de notification](../notification-channels.html) (mail, Slack, Microsoft Teams, Telegram, un webhook). Au moins l'un des deux est obligatoire.
- **Quand** : `onStatus`, quand un job se termine (`success`, `failed`, `aborted`, `warning` - un job qui [requiert une attention](../jobs/statuses.html#a-job-that-needs-attention) - ou `any`), et `onEvent`, quand il arrive quelque chose à un job (`launch`, `relaunch`, `delete`, `approve`, `reject` ou `any`).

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

## Comment les canaux sont utilisés

Un formulaire nomme ses canaux par leur nom, ici et dans son [approbation](approvals.html) :

- Les canaux de chat et webhook reçoivent un court message (le formulaire, le job, ce qui s'est passé) avec un lien vers le job.
- Un canal **mail** de la liste envoie le mail habituel aux `recipients` par ce serveur au lieu du serveur par défaut.
- Un nom qui n'existe pas, ou un canal de chat ou webhook désactivé, est ignoré et le journal l'indique.
- Un canal **mail** désactivé n'est pas ignoré : le mail passe par le canal mail par défaut, et le journal l'indique.

Une notification qui ne peut pas être envoyée est écrite dans le journal ; elle ne fait jamais échouer le job.

---

## Attributs

Les attributs de l'objet `notifications` :

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Commentaires</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obligatoire</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">ajouté dans la version {{var.version}}</span>{% endif %}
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
          <strong>Choix :</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (par défaut)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Par défaut :</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Exemples

Exemples de notifications, en YAML :

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La définition, en YAML :{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
