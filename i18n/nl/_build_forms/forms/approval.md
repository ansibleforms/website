---
layout: default
title: Goedkeuringspunten
parent: "Formuliertypen"
nav_order: 8
translated_from: 068e14af25fe0725e85a756a167801c307ecf3ef
---

# Goedkeuringspunten
{: .no_toc }

Zet een job stil tot iemand hem goedkeurt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Hoe het werkt

Een goedkeuringspunt zet de job stil op zijn plek in het formulier, tot een goedkeurder antwoordt:

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign approval_object = form_object.help | where: "name", "Approval point" | first %}

{{ approval_object.description | markdownify }}

---

## Je eigen job goedkeuren

Vanaf 7.3.0 kan de gebruiker die een job startte hem niet goedkeuren, ook niet met een van de rollen van de goedkeuring, dus er is een tweede persoon voor nodig; een admin kan altijd goedkeuren, ook zijn eigen jobs. Degene die de job startte, kan zijn eigen job nog wel afwijzen (intrekken). Stel `allowSelf: true` in wanneer hij hem ook mag goedkeuren, bijvoorbeeld in een testformulier:

```yaml
approval:
  title: Approve the change
  message: Please approve this change
  roles:
    - approvers
  allowSelf: true
```

---

## Goedkeurders en fasen

Vanaf 7.12.0 noemt een goedkeuring haar goedkeurders via `roles`, lokale `groups` (`local/<group>`) en `users` (`<type>/<username>`, een losse naam is lokaal), elk van de drie. Met `stages` verloopt de goedkeuring op volgorde: elke fase heeft eigen goedkeurders, `required`, `timeout` en `onTimeout`, en een optionele `title`. De volgende fase begint zodra er een is goedgekeurd; een afwijzing in welke fase ook beëindigt de job. Een teamleider, daarna 2 van de 3 DBA's:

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

Wie een fase heeft goedgekeurd, kan geen latere goedkeuren, dus elke fase vraagt een andere persoon; zet `allowSameApprover: true` om dat toe te staan. De jobpagina toont de fasen als keten, met de stemmen van de lopende fase en wie nog moet beslissen. Een formulier met één goedkeuring en zonder `stages` werkt zoals voorheen, als één fase.

In de designer bewerkt de sectie **Goedkeuring vragen** van het tabblad **Visueel** van een formulier de fasen: **Fase toevoegen** voegt er een toe, en elke fase heeft haar titel, rollen, groepen, gebruikers, quorum en time-out.

---

## Delegatie

Vanaf 7.12.0 draagt een afwezige gebruiker zijn goedkeuringen een tijdje over aan een andere gebruiker, een groep of een rol, via **Profiel > Goedkeuringen** (zie [Goedkeuringen](../profile/approvals.html)). Van de eerste tot de laatste dag keurt de gedelegeerde voor hem goed of af in elke fase die hem noemt, en de stemmen van de job zeggen dat: `approved by john, for ldap/maria`.

- Aan een groep of rol mag elk lid van de groep of iedereen met de rol stemmen, gecontroleerd bij het stemmen.
- Die stem zegt welke: `approved by john (ldap/DBAs), for ldap/maria`.
- Een gebruiker telt één keer mee in de `required` van een fase, of hij nu zelf stemt of zijn gedelegeerde.
- De gedelegeerde stemt nooit voor de gebruiker die de job startte, tenzij `allowSelf` is gezet.
- Een gedelegeerde kan niet doorgeven wat aan hem is gedelegeerd, en een geblokkeerde gebruiker delegeert niet en is geen gedelegeerde.

---

## Attributen

De attributen van een goedkeuringspunt:

<table>
  <thead>
    <tr>
      <th>Attribuut</th>
      <th>Opmerkingen</th>
    </tr>
  </thead>
  <tbody>
    {% for var in approval_object.items %}
    <tr>
      <td>
        <span id="approval_{{ var.name }}"><strong>{{ var.name }}</strong></span><br>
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
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Voorbeelden

Voorbeelden van goedkeuringspunten, in YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}De definitie, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
