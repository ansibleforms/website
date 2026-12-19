---
layout: default
title: Notificaciones de jobs
nav_order: 3
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: fe3bb864535233b6019020c62a6429856cc7a25c
---

# Notificaciones de jobs
{: .no_toc }

Un correo o mensaje de canal cuando un job termina o le pasa algo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Quién y cuándo

Las `notifications` de un formulario indican quién se entera de sus trabajos, y cuándo:

- **Quién**: `recipients`, direcciones de correo, y `channels`, los nombres de [canales de notificación](../notification-channels.html) (correo, Slack, Microsoft Teams, Telegram, un webhook). Se requiere al menos uno de los dos.
- **Cuándo**: `onStatus`, cuando un trabajo termina (`success`, `failed`, `aborted`, `warning` - un trabajo que [requiere atención](../jobs/statuses.html#a-job-that-needs-attention) - o `any`), y `onEvent`, cuando le ocurre algo a un trabajo (`launch`, `relaunch`, `delete`, `approve`, `reject` o `any`).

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

## Cómo se usan los canales

Un formulario nombra sus canales por su nombre, aquí y en su [aprobación](approvals.html):

- Los canales de chat y webhook reciben un mensaje corto (el formulario, el job, qué pasó) con un enlace al job.
- Un canal de **correo** de la lista envía el correo habitual a `recipients` por ese servidor en lugar del predeterminado.
- Un nombre que no existe, o un canal de chat o webhook desactivado, se omite y el registro lo indica.
- Un canal de **correo** desactivado no se omite: el correo sale por el canal de correo predeterminado, y el registro lo indica.

Una notificación que no se puede enviar se escribe en el registro; nunca hace fallar el job.

---

## Atributos

Los atributos del objeto `notifications`:

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentarios</th>
    </tr>
  </thead>
  <tbody>
    {% for var in notifications_object.items %}
    <tr>
      <td>
        <span id="{{notifications_object.name}}_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obligatorio</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / único</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">añadido en la versión {{var.version}}</span>{% endif %}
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
          <strong>Opciones:</strong><br>
          <ul class="af-choices-list">
            {% for c in var.choices %}
            <li>
              {% if c.name == var.default %}
              <span title="{{ c.description }}" class="af-default-choice">{{ c.name }} (predeterminado)</span>
              {% else %}
              <span title="{{ c.description }}">{{ c.name }}</span>
              {% endif %}
            </li>
            {% endfor %}
          </ul>
        </div>
        {% elsif var.default != nil %}               
        <div>
          <strong>Valor predeterminado:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Ejemplos

Ejemplos de notificaciones, en YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definición, en YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
