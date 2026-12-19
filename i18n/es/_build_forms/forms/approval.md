---
layout: default
title: Puntos de aprobación
parent: "Tipos de formulario"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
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

Desde 7.3.0, el usuario que lanzó un trabajo no puede aprobarlo, aunque tenga uno de los roles de la aprobación, así que hace falta una segunda persona; un administrador siempre puede aprobar, también sus propios trabajos. Quien lo lanzó sí puede rechazar (retirar) su propio trabajo. Pon `allowSelf: true` cuando también pueda aprobarlo, por ejemplo en un formulario de prueba:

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

Desde la 7.12.0 una aprobación nombra a sus aprobadores por `roles`, `groups` locales (`local/<group>`) y `users` (`<type>/<username>`, un nombre solo es local), cualquiera de los tres. Con `stages`, la aprobación avanza en orden: cada etapa tiene sus propios aprobadores, `required`, `timeout` y `onTimeout`, y un `title` opcional. La siguiente etapa empieza cuando una se aprueba; un rechazo en cualquier etapa termina el trabajo. Un jefe de equipo, luego 2 de 3 DBA:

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

Quien aprobó una etapa no puede aprobar una posterior, así que cada etapa requiere otra persona; pon `allowSameApprover: true` para permitirlo. La página del trabajo muestra las etapas en cadena, con los votos de la etapa en curso y quién falta por decidir. Un formulario con una sola aprobación y sin `stages` funciona como antes, como una etapa.

En el diseñador, la sección **Pedir aprobación** de la pestaña **Visual** de un formulario edita las etapas: **Añadir etapa** añade una, y cada una tiene su título, roles, grupos, usuarios, quórum y tiempo límite.

---

## Delegación

Desde la 7.12.0 un usuario ausente cede sus aprobaciones a otro usuario, un grupo o un rol durante un tiempo, desde **Perfil > Aprobaciones** (ver [Aprobaciones](../profile/approvals.html)). Del primer al último día, el delegado aprueba o rechaza por él en cada etapa que lo nombra, y los votos del trabajo lo indican: `approved by john, for ldap/maria`.

- A un grupo o un rol, puede votar cualquier miembro del grupo o quien tenga el rol, comprobado al votar.
- Su voto dice cuál: `approved by john (ldap/DBAs), for ldap/maria`.
- Un usuario cuenta una vez en el `required` de una etapa, vote él o su delegado.
- El delegado nunca vota por el usuario que lanzó el trabajo, salvo que se defina `allowSelf`.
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

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definición, en YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
