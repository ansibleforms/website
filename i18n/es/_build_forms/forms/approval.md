---
layout: default
title: "Puntos de aprobación"
parent: "Archivos de formulario"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
---

# Puntos de aprobación
{: .no_toc }

Pausa un trabajo hasta que alguien lo apruebe
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cómo funciona

Un punto de aprobación pausa el trabajo en su posición dentro del formulario hasta que un aprobador responde:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Aprobar tu propio trabajo

Desde la 7.3.0, el usuario que lanzó un trabajo no puede aprobarlo, aunque tenga uno de los roles de la aprobación, así que hace falta una segunda persona; un administrador siempre puede aprobar, también sus propios trabajos. Quien lo lanzó y es uno de sus aprobadores sí puede rechazar su propio trabajo, para retirarlo. Pon `allowSelf: true` cuando también pueda aprobarlo, por ejemplo en un formulario de prueba:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Aprobadores y etapas

Desde la 7.12.0 una aprobación nombra a sus aprobadores por `roles`, `groups` (`<type>/<group>`) y `users` (`<type>/<username>`), cualquiera de los tres. El tipo es `local`, `ldap`, `entraid` u `oidc`, y un nombre solo es local. Una aprobación que no nombra a nadie espera a un admin. Con `stages`, la aprobación avanza en orden: cada etapa tiene sus propios aprobadores, `required`, `timeout` y `onTimeout`, y opcionalmente un `title`, `notifications` y `channels` propios. La siguiente etapa empieza cuando una se aprueba; un rechazo en cualquier etapa termina el trabajo. Un jefe de equipo, luego 2 de 3 DBA:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  stages:
    - title: Team lead
      users:
        - ldap/maria
    - title: DBAs
      groups:
        - local/dbas
      required: 2
      timeout: 86400       # seconds, one day
      onTimeout: reject
```

Quien aprobó una etapa no puede aprobar una posterior, así que cada etapa requiere otra persona; pon `allowSameApprover: true` para permitirlo. Un admin siempre puede. La página del trabajo muestra las etapas en cadena, con los votos de la etapa en curso y quién falta por decidir. Un formulario con una sola aprobación y sin `stages` funciona como antes, como una etapa.

En el diseñador, la sección **Pedir aprobación** de la pestaña **Visual** de un formulario edita las etapas: **Añadir etapa** añade una, y cada una tiene su título, roles, grupos, usuarios, quórum y tiempo límite.

---

## Varios aprobadores

Desde la 7.12.0 `required` dice cuántas personas distintas deben aprobar antes de que se ejecute el trabajo, 1 por defecto. Aquí deben estar de acuerdo dos de los DBA:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- El trabajo sigue esperando hasta entonces, y su salida cuenta los votos: `approved by alice, 1 of 2`.
- Cada persona vota una vez. El voto de un delegado cuenta por la persona a la que sustituye.
- Un solo rechazo lo deniega, por muchos que hayan aprobado antes.
- Un admin cuenta como un aprobador.
- Un `required` mayor que el número de `users`, sin roles ni grupos, se rechaza al guardar el formulario: nunca se podría alcanzar.

Con `stages`, cada etapa tiene un `required` propio.

---

## Un límite de tiempo

Desde la 7.12.0 `timeout` dice cuántos segundos espera el trabajo su aprobación, y `onTimeout` qué pasa entonces: `reject`, el valor por defecto, o `approve`. Este se rechaza al cabo de un día:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Sin un `timeout`, o con `0`, el trabajo espera hasta que alguien decida o, desde la 7.14.0, hasta el límite de tiempo de la instancia, cuando lo tiene.
- Con `required` mayor que 1, `onTimeout` decide, sin importar cuántos hayan aprobado hasta entonces.
- Con `stages`, cada etapa tiene el suyo; una aprobada por su límite de tiempo inicia la siguiente etapa.
- La salida del trabajo lo dice, `expired after 86400 seconds` o `automatically approved after 86400 seconds`. No es un voto.
- Una [notificación](../notifications/jobs.html) con `onEvent: [timeout]` te avisa de ello.

Desde la 7.14.0 un admin puede definir un límite de tiempo en horas para todas las aprobaciones sin un `timeout` propio: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), en **Configuración > Sistema > Trabajos**, en la pestaña **Límites**. Es `0` por defecto, que no pone ningún límite.

- Un trabajo que espera ese tiempo se rechaza, y su salida dice `expired after 48 h (APPROVAL_MAX_HOURS)`. También se envía el evento `timeout`.
- Una aprobación con un `timeout` lo conserva, sea más corto o más largo, con su `onTimeout`.
- Con `stages`, cada etapa sin un `timeout` cuenta desde su propio inicio.
- Un cambio se aplica sin reiniciar, también a los trabajos que ya esperan.

La [tarea del sistema](../jobs/system-tasks.html) **Terminar aprobaciones expiradas** comprueba ambos cada minuto.

---

## Quién votó

Desde la 7.12.0 se guarda cada voto: quién aprobó o rechazó, cuándo, por quién y un comentario opcional. La página del trabajo los muestra en **Votos**, y se conservan después de que se limpie el trabajo. Consulta [Quién votó](../profile/approvals/answering.html#who-voted).

---

## En un workflow

Un [workflow](../workflows/running.html#approvals) pide una aprobación en sus nodos de aprobación, con los aprobadores, las etapas y los canales del `approval` de su formulario. Un nodo puede fijar su propio quórum y su propio límite de tiempo.

---

## Pedirla en Slack, Teams, Telegram o por correo

Una aprobación envía su solicitud a las direcciones de correo de `notifications` y a los [canales de notificación](../notification-channels.html) de `channels`:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  notifications:
    - dba-team@example.com
  channels:
    - dba-slack
    - dba-teams
```

Desde la 7.12.0 el mensaje tiene **Aprobar** y **Rechazar**. Votan en el propio Slack cuando el canal usa una [app de Slack](../notification-channels/slack.html#voting-from-slack), y abren la revisión del trabajo en AnsibleForms desde un webhook de Slack, Microsoft Teams, Telegram y el correo. Consulta [Solicitudes de aprobación](../notifications/approvals.html).

---

## Delegación

Desde la 7.12.0 un usuario ausente cede sus aprobaciones a otro usuario, un grupo o un rol durante un tiempo, desde **Perfil > Aprobaciones** (ver [Aprobaciones](../profile/approvals.html)). Del primer al último día, el delegado aprueba o rechaza por él en cada etapa que lo nombra, y los votos del trabajo lo indican: `approved by john, for ldap/maria`.

- A un grupo o un rol, puede votar cualquier miembro del grupo o quien tenga el rol, comprobado al votar.
- Su voto dice cuál: `approved by john (ldap/DBAs), for ldap/maria`.
- Un usuario cuenta una vez en el `required` de una etapa, vote él o su delegado.
- El delegado nunca aprueba por el usuario que lanzó el trabajo, salvo que se defina `allowSelf`, pero puede rechazarlo por él.
- Un delegado no puede pasar a otro lo que le delegaron, y un usuario bloqueado ni delega ni es delegado.

---

## Atributos

Los atributos de un punto de aprobación:

<table>
  <thead>
    <tr>
      <th>Atributo</th>
      <th>Comentarios</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Ejemplos

Ejemplos de puntos de aprobación, en YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
