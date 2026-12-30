---
layout: default
title: "Notificaciones de trabajos"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# Notificaciones de trabajos
{: .no_toc }

Un correo o un mensaje cuando un trabajo termina o le pasa algo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Para qué sirven

Un formulario puede contar a la gente cómo van sus trabajos. Un formulario de parches nocturnos, por ejemplo, puede no decir nada cuando todo va bien y publicar en el canal de Teams del equipo de operaciones, y enviarles un correo, en cuanto una ejecución falla. Todo se define en las `notifications` del formulario, así que cada formulario decide por sí mismo quién se entera y cuándo.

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

## Quién se entera

`recipients` son direcciones de correo: cada una recibe un correo. `channels` son los nombres de [canales de notificación](../notification-channels.html) que un admin añadió en **Conexiones > Notificaciones**: Slack, Microsoft Teams, Telegram o un webhook, y cada uno recibe un mensaje corto que nombra el formulario, el trabajo y lo que pasó, con un enlace al trabajo. Un formulario necesita una de las dos listas, o ambas.

En `channels` también se puede nombrar un canal de correo. El correo a los `recipients` sale entonces por ese servidor en lugar del predeterminado, lo que conviene a un formulario cuyos correos deben salir por un relay concreto. Sin `recipients`, un canal de correo no envía nada.

El correo sobre un trabajo terminado lleva la salida del trabajo; los canales de chat y los webhooks solo reciben el mensaje breve.

---

## Cuándo se envía

Dos listas dicen cuándo: `onStatus` para cómo termina un trabajo, `onEvent` para lo que le ocurre por el camino. Sin `onStatus`, se envía cada final, como con `any`, también cuando el formulario define `onEvent`; una lista vacía, `onStatus: []`, no envía ninguno.

`onStatus` se dispara cuando termina un trabajo:

- `success`, `failed` o `aborted`, el resultado del trabajo;
- `warning`, un trabajo que terminó pero [requiere atención](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (desde la 7.12.0), un trabajo que terminó en éxito, aviso o fallo y cambió algo en un host; el mensaje nombra los hosts que cambió;
- `abandoned` (desde la 7.14.0), un trabajo que AnsibleForms perdió, porque desapareció su runner o el nodo que lo seguía;
- `any`, cualquiera de estos finales.

Un trabajo rechazado no es aquí un final, sino el evento `reject` de más abajo, o `timeout` cuando se agotó el tiempo de su aprobación. Hasta la 7.13 un trabajo `abandoned` no envía nada.

Desde la 7.14.0 `any`, o la ausencia de `onStatus`, incluye un [trabajo abandonado](../jobs/cleanup.html#abandoned-jobs), y `failed` no. Su mensaje se envía una vez, 10 minutos o más después de que se abandone el trabajo, y solo si lo sigue estando: un trabajo que se vuelve a seguir y termina en ese tiempo envía en su lugar su final real.

`onEvent` se dispara cuando le pasa algo a un trabajo por el camino:

- `launch` y `relaunch`, cuando empieza o vuelve a empezar;
- `approve` y `reject`, cuando se decide su aprobación, y `timeout`, cuando la decidió el tiempo de espera de la aprobación o, desde la 7.14.0, el límite de tiempo de la instancia (`APPROVAL_MAX_HOURS`);
- `delete`, cuando se elimina el trabajo;
- `any`, cualquiera de ellos.

Una aprobación en varias [etapas](../forms/approval.html#approvers-and-stages) envía `approve` una sola vez, cuando se aprueba su última etapa. Un paso de un formulario multistep puede tener sus propias `notifications`: envían su `launch` y cómo terminó, mientras que los eventos de su aprobación siguen las `notifications` del formulario.

Un formulario que quiere enterarse de cada decisión sobre sus aprobaciones, y de los fallos, combina las dos:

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

## Cuando un mensaje no puede salir

Un nombre de canal que no existe, o un canal de chat o webhook desactivado, se omite, y el registro del servidor lo indica. Un canal de correo desactivado no se omite: el correo sale en su lugar por el canal de correo predeterminado, y el registro también lo indica. No sale ningún correo mientras la **URL raíz pública** (**Sistema > General**, pestaña **Servidor**) esté vacía. Un mensaje que no se puede enviar se escribe en el registro y nunca hace fallar el trabajo.

Los correos se construyen a partir de plantillas HTML que puedes sustituir por las tuyas: consulta [Plantillas de correo](#mail-templates).

---

## Plantillas de correo

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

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
        {% if var.required==true %}<span class="af-required"> / required</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / unique</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">added in version {{var.version}}</span>{% endif %}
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
              <span title="{{ c.description | normalize_whitespace | escape_once }}" class="af-default-choice">{{ c.name }} {{ site.data.ui[site.docs_language].default_choice }}</span>
              {% else %}
              <span title="{{ c.description | normalize_whitespace | escape_once }}">{{ c.name }}</span>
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
