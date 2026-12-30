---
layout: default
title: "Genehmigungspunkte"
parent: "Formulardateien"
nav_order: 6
translated_from: 1a92f5e0efea46e97b6e462891fde124b7f755de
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

Ab 7.3.0 kann der Benutzer, der einen Job gestartet hat, ihn nicht genehmigen, selbst mit einer der Rollen der Genehmigung; es braucht also eine zweite Person. Ein Admin kann immer genehmigen, auch die eigenen Jobs. Wer den Job gestartet hat und zu den Genehmigern gehört, kann ihn weiterhin ablehnen, um ihn zurückzuziehen. Setzen Sie `allowSelf: true`, wenn er ihn auch genehmigen darf, etwa in einem Testformular:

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

Ab 7.12.0 nennt eine Genehmigung ihre Genehmiger über `roles`, `groups` (`<type>/<group>`) und `users` (`<type>/<username>`), beliebig kombiniert. Der Typ ist `local`, `ldap`, `entraid` oder `oidc`, und ein bloßer Name ist lokal. Eine Genehmigung, die niemanden nennt, wartet auf einen Admin. Mit `stages` läuft die Genehmigung der Reihe nach: Jede Stufe hat ihre eigenen Genehmiger, `required`, `timeout` und `onTimeout` sowie optional einen eigenen `title`, eigene `notifications` und eigene `channels`. Die nächste Stufe beginnt, wenn eine genehmigt ist; eine Ablehnung in einer beliebigen Stufe beendet den Job. Ein Teamleiter, dann 2 von 3 DBAs:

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

Wer eine Stufe genehmigt hat, kann keine spätere genehmigen, sodass jede Stufe eine andere Person braucht; setzen Sie `allowSameApprover: true`, um es zu erlauben. Ein Admin kann es immer. Die Jobseite zeigt die Stufen als Kette, mit den Stimmen der laufenden Stufe und wer noch entscheiden muss. Ein Formular mit einer einzigen Genehmigung ohne `stages` funktioniert wie bisher, als eine Stufe.

Im Designer bearbeitet der Abschnitt **Genehmigung anfordern** im Tab **Visuell** eines Formulars die Stufen: **Stufe hinzufügen** fügt eine hinzu, und jede hat ihren Titel, ihre Rollen, Gruppen, Benutzer, ihr Quorum und ihr Timeout.

---

## Mehrere Genehmiger

Ab 7.12.0 sagt `required`, wie viele verschiedene Personen genehmigen müssen, bevor der Job läuft, standardmäßig 1. Hier müssen zwei der DBAs zustimmen:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  required: 2
```

- Der Job wartet bis dahin weiter, und seine Ausgabe zählt die Stimmen: `approved by alice, 1 of 2`.
- Jede Person stimmt einmal ab. Die Stimme eines Vertreters zählt für die Person, die er vertritt.
- Eine Ablehnung genügt, um den Job abzulehnen, egal wie viele vorher genehmigt haben.
- Ein Admin zählt als ein Genehmiger.
- Ein `required` über der Anzahl der `users`, ohne Rollen und Gruppen, wird beim Speichern des Formulars abgelehnt: Es könnte nie erfüllt werden.

Mit `stages` hat jede Stufe ein eigenes `required`.

---

## Eine Frist

Ab 7.12.0 sagt `timeout`, wie viele Sekunden der Job auf seine Genehmigung wartet, und `onTimeout`, was dann geschieht: `reject`, der Standard, oder `approve`. Dieser wird nach einem Tag abgelehnt:

```yaml
approval:
  title: Production database change
  message: Please approve this change
  roles:
    - dba
  timeout: 86400
  onTimeout: reject
```

- Ohne `timeout` oder mit `0` wartet der Job, bis jemand entscheidet oder, ab 7.14.0, bis zum Zeitlimit der Instanz, wenn sie eines hat.
- Mit `required` über 1 entscheidet `onTimeout`, egal wie viele bis dahin genehmigt haben.
- Mit `stages` hat jede Stufe ihre eigene Frist; eine durch Fristablauf genehmigte startet die nächste Stufe.
- Die Ausgabe des Jobs sagt es: `expired after 86400 seconds` oder `automatically approved after 86400 seconds`. Das ist keine Stimme.
- Eine [Benachrichtigung](../notifications/jobs.html) mit `onEvent: [timeout]` informiert Sie darüber.

Ab 7.14.0 kann ein Admin ein Zeitlimit in Stunden für jede Genehmigung ohne eigenes `timeout` setzen: [`APPROVAL_MAX_HOURS`](../customization/features.html#env_APPROVAL_MAX_HOURS), unter **Einstellungen > System > Jobs**, Tab **Grenzen**. Es ist standardmäßig `0`, was kein Limit setzt.

- Ein Job, der so lange wartet, wird abgelehnt, und seine Ausgabe sagt `expired after 48 h (APPROVAL_MAX_HOURS)`. Auch das Ereignis `timeout` wird gesendet.
- Eine Genehmigung mit einem `timeout` behält es, ob kürzer oder länger, samt ihrem `onTimeout`.
- Mit `stages` zählt jede Stufe ohne `timeout` ab ihrem eigenen Beginn.
- Eine Änderung gilt ohne Neustart, auch für die bereits wartenden Jobs.

Die [Systemaufgabe](../jobs/system-tasks.html) **Abgelaufene Genehmigungen beenden** prüft beides jede Minute.

---

## Wer abgestimmt hat

Ab 7.12.0 wird jede Stimme aufbewahrt: wer genehmigt oder abgelehnt hat, wann, für wen, und ein optionaler Kommentar. Die Seite des Jobs zeigt sie unter **Stimmen**, und sie bleiben auch nach der Bereinigung des Jobs erhalten. Siehe [Wer abgestimmt hat](../profile/approvals/answering.html#who-voted).

---

## In einem Workflow

Ein [Workflow](../workflows/running.html#approvals) bittet an seinen Genehmigungsknoten um eine Genehmigung, mit den Genehmigern, Stufen und Kanälen der `approval` seines Formulars. Ein Knoten kann ein eigenes Quorum und eine eigene Frist setzen.

---

## In Slack, Teams, Telegram oder per E-Mail fragen

Eine Genehmigung sendet ihre Anfrage an die E-Mail-Adressen in `notifications` und an die [Benachrichtigungskanäle](../notification-channels.html) in `channels`:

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

Ab 7.12.0 hat die Nachricht **Genehmigen** und **Ablehnen**. Damit wird direkt in Slack abgestimmt, wenn der Kanal eine [Slack-App](../notification-channels/slack.html#voting-from-slack) verwendet; bei einem Slack-Webhook, Microsoft Teams, Telegram und E-Mail öffnen die Schaltflächen die Prüfung des Jobs in AnsibleForms. Siehe [Genehmigungsanfragen](../notifications/approvals.html).

---

## Vertretung

Ab 7.12.0 übergibt ein abwesender Benutzer seine Genehmigungen für eine Weile an einen anderen Benutzer, eine Gruppe oder eine Rolle, unter **Profil > Genehmigungen** (siehe [Genehmigungen](../profile/approvals.html)). Vom ersten bis zum letzten Tag genehmigt oder lehnt die Vertretung für ihn in jeder Stufe ab, die ihn nennt, und die Stimmen des Jobs sagen es: `approved by john, for ldap/maria`.

- An eine Gruppe oder Rolle darf jedes Mitglied der Gruppe oder jeder mit der Rolle abstimmen, geprüft bei der Abstimmung.
- Seine Stimme sagt, über welche: `approved by john (ldap/DBAs), for ldap/maria`.
- Ein Benutzer zählt einmal im `required` einer Stufe, ob er selbst oder seine Vertretung abstimmt.
- Die Vertretung genehmigt nie für den Benutzer, der den Job gestartet hat, außer `allowSelf` ist gesetzt, darf den Job aber für ihn ablehnen.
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

## Beispiele

Beispiele für Genehmigungspunkte, in YAML:

{% for example in approval_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
