---
layout: default
title: "Goedkeuringspunten"
parent: "Formulierbestanden"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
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

Vanaf 7.3.0 kan de gebruiker die een job startte hem niet goedkeuren, ook niet met een van de rollen van de goedkeuring, dus er is een tweede persoon voor nodig; een admin kan altijd goedkeuren, ook zijn eigen jobs. Wie de job startte en een van de goedkeurders is, kan zijn eigen job nog wel afwijzen, om hem in te trekken. Stel `allowSelf: true` in wanneer hij hem ook mag goedkeuren, bijvoorbeeld in een testformulier:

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

Vanaf 7.12.0 noemt een goedkeuring haar goedkeurders via `roles`, `groups` (`<type>/<group>`) en `users` (`<type>/<username>`), elk van de drie. Het type is `local`, `ldap`, `entraid` of `oidc`, en een losse naam is lokaal. Een goedkeuring die niemand noemt, wacht op een admin. Met `stages` verloopt de goedkeuring op volgorde: elke fase heeft eigen goedkeurders, `required`, `timeout` en `onTimeout`, en optioneel een eigen `title`, `notifications` en `channels`. De volgende fase begint zodra er een is goedgekeurd; een afwijzing in welke fase ook beëindigt de job. Een teamleider, daarna 2 van de 3 DBA's:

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

Wie een fase heeft goedgekeurd, kan geen latere goedkeuren, dus elke fase vraagt een andere persoon; zet `allowSameApprover: true` om dat toe te staan. Een admin kan het altijd. De jobpagina toont de fasen als keten, met de stemmen van de lopende fase en wie nog moet beslissen. Een formulier met één goedkeuring en zonder `stages` werkt zoals voorheen, als één fase.

In de designer bewerkt de sectie **Goedkeuring vragen** van het tabblad **Visueel** van een formulier de fasen: **Fase toevoegen** voegt er een toe, en elke fase heeft haar titel, rollen, groepen, gebruikers, quorum en time-out.

---

## Meerdere goedkeurders

Vanaf 7.12.0 zegt `required` hoeveel verschillende mensen moeten goedkeuren voordat de job draait, standaard 1. Hier moeten twee van de DBA's akkoord gaan:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- Tot dan blijft de job wachten, en zijn uitvoer telt de stemmen: `approved by alice, 1 of 2`.
- Iedereen stemt één keer. De stem van een gedelegeerde telt voor degene die hij vervangt.
- Eén afwijzing weigert de job, hoeveel mensen hem ook al goedkeurden.
- Een admin telt als één goedkeurder.
- Een `required` die hoger is dan het aantal `users`, zonder rollen of groepen, wordt geweigerd bij het opslaan van het formulier: die zou nooit gehaald kunnen worden.

Met `stages` heeft elke fase een eigen `required`.

---

## Een tijdslimiet

Vanaf 7.12.0 zegt `timeout` hoeveel seconden de job op zijn goedkeuring wacht, en `onTimeout` wat er dan gebeurt: `reject`, de standaard, of `approve`. Deze wordt na een dag afgewezen:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Zonder `timeout`, of met `0`, wacht de job totdat iemand beslist of, vanaf 7.14.0, tot de tijdslimiet van de instantie, als die er een heeft.
- Met een `required` boven 1 beslist `onTimeout`, hoeveel mensen er dan ook al goedkeurden.
- Met `stages` heeft elke fase haar eigen tijdslimiet; een fase die door haar time-out wordt goedgekeurd, start de volgende fase.
- De uitvoer van de job meldt het, `expired after 86400 seconds` of `automatically approved after 86400 seconds`. Het is geen stem.
- Een [melding](../notifications/jobs.html) met `onEvent: [timeout]` laat het je weten.

Vanaf 7.14.0 kan een admin een tijdslimiet in uren instellen voor elke goedkeuring zonder eigen `timeout`: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), onder **Instellingen > Systeem > Jobs**, op het tabblad **Limieten**. Die is standaard `0`, wat geen limiet instelt.

- Een job die zo lang wacht, wordt afgewezen, en zijn uitvoer meldt `expired after 48 h (APPROVAL_MAX_HOURS)`. De gebeurtenis `timeout` wordt ook verstuurd.
- Een goedkeuring met een `timeout` houdt die, korter of langer, met haar `onTimeout`.
- Met `stages` telt elke fase zonder `timeout` vanaf haar eigen start.
- Een wijziging geldt zonder herstart, ook voor de jobs die al wachten.

De [systeemtaak](../jobs/system-tasks.html) **Verlopen goedkeuringen beëindigen** controleert beide elke minuut.

---

## Wie heeft gestemd

Vanaf 7.12.0 wordt elke stem bewaard: wie goedkeurde of afwees, wanneer, voor wie, en een optionele opmerking. De pagina van de job toont ze onder **Stemmen**, en ze blijven bestaan nadat de job is opgeruimd. Zie [Wie heeft gestemd](../profile/approvals/answering.html#who-voted).

---

## In een workflow

Een [workflow](../workflows/running.html#approvals) vraagt om goedkeuring bij zijn goedkeuringsknooppunten, met de goedkeurders, fasen en kanalen van de `approval` van zijn formulier. Een knooppunt kan een eigen quorum en tijdslimiet instellen.

---

## Vragen in Slack, Teams, Telegram of per mail

Een goedkeuring stuurt haar verzoek naar de mailadressen in `notifications` en naar de [meldingskanalen](../notification-channels.html) in `channels`:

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

Vanaf 7.12.0 heeft het bericht **Goedkeuren** en **Afwijzen**. Ze stemmen in Slack zelf als het kanaal een [Slack-app](../notification-channels/slack.html#voting-from-slack) gebruikt, en openen de beoordeling van de job in AnsibleForms vanuit een Slack-webhook, Microsoft Teams, Telegram en mail. Zie [Goedkeuringsverzoeken](../notifications/approvals.html).

---

## Delegatie

Vanaf 7.12.0 draagt een afwezige gebruiker zijn goedkeuringen een tijdje over aan een andere gebruiker, een groep of een rol, via **Profiel > Goedkeuringen** (zie [Goedkeuringen](../profile/approvals.html)). Van de eerste tot de laatste dag keurt de gedelegeerde voor hem goed of af in elke fase die hem noemt, en de stemmen van de job zeggen dat: `approved by john, for ldap/maria`.

- Aan een groep of rol mag elk lid van de groep of iedereen met de rol stemmen, gecontroleerd bij het stemmen.
- Die stem zegt welke: `approved by john (ldap/DBAs), for ldap/maria`.
- Een gebruiker telt één keer mee in de `required` van een fase, of hij nu zelf stemt of zijn gedelegeerde.
- De gedelegeerde keurt nooit goed namens de gebruiker die de job startte, tenzij `allowSelf` is gezet, maar mag wel namens die gebruiker afwijzen.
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

## Voorbeelden

Voorbeelden van goedkeuringspunten, in YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
