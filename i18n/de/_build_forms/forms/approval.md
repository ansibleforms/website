---
layout: default
title: Genehmigungspunkte
parent: "Formulartypen"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
---

# Genehmigungspunkte
{: .no_toc }

Einen Job anhalten, bis jemand ihn genehmigt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Funktionsweise

Ein Genehmigungspunkt hält den Job an seiner Stelle im Formular an, bis ein Genehmiger darauf antwortet:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Den eigenen Job genehmigen

Ab 7.3.0 kann der Benutzer, der einen Job gestartet hat, ihn nicht genehmigen, selbst mit einer der Rollen der Genehmigung; es braucht also eine zweite Person. Ein Admin kann immer genehmigen, auch die eigenen Jobs. Der Starter kann seinen eigenen Job weiterhin ablehnen (zurückziehen). Setzen Sie `allowSelf: true`, wenn er ihn auch genehmigen darf, etwa in einem Testformular:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Genehmiger und Stufen

Ab 7.12.0 nennt eine Genehmigung ihre Genehmiger über `roles`, lokale `groups` (`local/<group>`) und `users` (`<type>/<username>`, ein bloßer Name ist lokal), beliebig kombiniert. Mit `stages` läuft die Genehmigung der Reihe nach: Jede Stufe hat ihre eigenen Genehmiger, `required`, `timeout` und `onTimeout` sowie einen optionalen `title`. Die nächste Stufe beginnt, wenn eine genehmigt ist; eine Ablehnung in einer beliebigen Stufe beendet den Job. Ein Teamleiter, dann 2 von 3 DBAs:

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

Wer eine Stufe genehmigt hat, kann keine spätere genehmigen, sodass jede Stufe eine andere Person braucht; setzen Sie `allowSameApprover: true`, um es zu erlauben. Die Jobseite zeigt die Stufen als Kette, mit den Stimmen der laufenden Stufe und wer noch entscheiden muss. Ein Formular mit einer einzigen Genehmigung ohne `stages` funktioniert wie bisher, als eine Stufe.

Im Designer bearbeitet der Abschnitt **Genehmigung anfordern** im Tab **Visuell** eines Formulars die Stufen: **Stufe hinzufügen** fügt eine hinzu, und jede hat ihren Titel, ihre Rollen, Gruppen, Benutzer, ihr Quorum und ihr Timeout.

---

## Vertretung

Ab 7.12.0 übergibt ein abwesender Benutzer seine Genehmigungen für eine Weile an einen anderen Benutzer, eine Gruppe oder eine Rolle, unter **Profil > Genehmigungen** (siehe [Genehmigungen](../profile/approvals.html)). Vom ersten bis zum letzten Tag genehmigt oder lehnt die Vertretung für ihn in jeder Stufe ab, die ihn nennt, und die Stimmen des Jobs sagen es: `approved by john, for ldap/maria`.

- An eine Gruppe oder Rolle darf jedes Mitglied der Gruppe oder jeder mit der Rolle abstimmen, geprüft bei der Abstimmung.
- Seine Stimme sagt, über welche: `approved by john (ldap/DBAs), for ldap/maria`.
- Ein Benutzer zählt einmal im `required` einer Stufe, ob er selbst oder seine Vertretung abstimmt.
- Die Vertretung stimmt nie für den Benutzer ab, der den Job gestartet hat, außer `allowSelf` ist gesetzt.
- Eine Vertretung kann nicht weitergeben, was ihr übertragen wurde, und ein gesperrter Benutzer überträgt weder noch vertritt er.

---

## Attribute

Die Attribute eines Genehmigungspunkts:

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Kommentare</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Beispiele

Beispiele für Genehmigungspunkte, in YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}Die Definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
