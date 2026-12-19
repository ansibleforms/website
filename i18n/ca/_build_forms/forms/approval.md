---
layout: default
title: Punts d'aprovació
parent: "Tipus de formulari"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
---

# Punts d'aprovació
{: .no_toc }

Atura una tasca fins que algú l'aprovi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Com funciona

Un punt d'aprovació atura la tasca en el lloc que ocupa al formulari fins que un aprovador hi respon:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Aprovar la teva pròpia tasca

A partir de la 7.3.0, l'usuari que ha llançat una tasca no la pot aprovar, encara que tingui un dels rols de l'aprovació, de manera que cal una segona persona; un administrador sempre pot aprovar, també les seves pròpies tasques. Qui l'ha llançada encara pot rebutjar (retirar) la seva pròpia tasca. Posa `allowSelf: true` quan també la pugui aprovar, per exemple en un formulari de proves:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Aprovadors i etapes

Des de la 7.12.0 una aprovació anomena els seus aprovadors per `roles`, `groups` locals (`local/<group>`) i `users` (`<type>/<username>`, un nom sol és local), qualsevol dels tres. Amb `stages`, l'aprovació avança en ordre: cada etapa té els seus aprovadors, `required`, `timeout` i `onTimeout`, i un `title` opcional. La següent etapa comença quan una s'aprova; un rebuig a qualsevol etapa acaba la tasca. Un cap d'equip, després 2 de 3 DBA:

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

Qui ha aprovat una etapa no pot aprovar-ne una de posterior, així que cada etapa demana una altra persona; posa `allowSameApprover: true` per permetre-ho. La pàgina de la tasca mostra les etapes en cadena, amb els vots de l'etapa en curs i qui ha de decidir encara. Un formulari amb una sola aprovació i sense `stages` funciona com abans, com una etapa.

Al dissenyador, la secció **Demanar aprovació** de la pestanya **Visual** d'un formulari edita les etapes: **Afegir etapa** n'afegeix una, i cadascuna té el seu títol, rols, grups, usuaris, quòrum i temps límit.

---

## Delegació

Des de la 7.12.0 un usuari absent cedeix les seves aprovacions a un altre usuari, un grup o un rol durant un temps, des de **Perfil > Aprovacions** (vegeu [Aprovacions](../profile/approvals.html)). Del primer a l'últim dia, el delegat aprova o rebutja per ell a cada etapa que l'anomena, i els vots de la tasca ho diuen: `approved by john, for ldap/maria`.

- A un grup o un rol, pot votar qualsevol membre del grup o qui tingui el rol, comprovat en votar.
- El seu vot diu quin: `approved by john (ldap/DBAs), for ldap/maria`.
- Un usuari compta una vegada al `required` d'una etapa, voti ell o el seu delegat.
- El delegat mai vota per l'usuari que va llançar la tasca, tret que es defineixi `allowSelf`.
- Un delegat no pot passar a un altre el que li han delegat, i un usuari bloquejat ni delega ni és delegat.

---

## Atributs

Els atributs d'un punt d'aprovació:

<table>
  <thead>
    <tr>
      <th>Atribut</th>
      <th>Comentaris</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
        <span class="af-type">{{ var.type}}</span>
        {% if var.required==true %}<span class="af-required"> / obligatori</span>{% endif %}
        {% if var.unique==true %}<span class="af-unique"> / únic</span>{% endif %}
        <br>
        {% if var.version %}<span class="af-version">afegit a la versió {{var.version}}</span>{% endif %}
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

## Exemples

Exemples de punts d'aprovació, en YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}La definició, en YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
