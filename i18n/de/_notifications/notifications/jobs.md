---
layout: default
title: "Job-Benachrichtigungen"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# Job-Benachrichtigungen
{: .no_toc }

Eine Mail oder Chatnachricht, wenn ein Job endet oder ihm etwas geschieht
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wofür sie da sind

Ein Formular kann Leuten mitteilen, wie seine Jobs laufen. Ein nächtliches Patch-Formular etwa kann still bleiben, wenn alles gut geht, und in den Teams-Kanal des Betriebsteams posten und ihm eine Mail schicken, sobald ein Lauf fehlschlägt. Alles steht in den `notifications` des Formulars, sodass jedes Formular selbst entscheidet, wer davon erfährt und wann.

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

## Wer davon erfährt

`recipients` sind Mailadressen: Jede bekommt eine Mail. `channels` sind die Namen von [Benachrichtigungskanälen](../notification-channels.html), die ein Admin unter **Verbindungen > Benachrichtigungen** angelegt hat: Slack, Microsoft Teams, Telegram oder ein Webhook, die jeweils eine kurze Nachricht mit Formular, Job und Geschehen bekommen, mit einem Link zum Job. Ein Formular braucht eines von beiden oder beide.

Auch ein Mailkanal kann in `channels` stehen. Die Mail an die `recipients` geht dann über diesen Server statt über den Standardserver, was zu einem Formular passt, dessen Mails über ein bestimmtes Relay hinausgehen müssen. Ohne `recipients` sendet ein Mailkanal nichts.

Die Mail über einen beendeten Job enthält die Ausgabe des Jobs; die Chat-Kanäle und Webhooks erhalten nur die kurze Nachricht.

---

## Wann gesendet wird

Zwei Listen sagen, wann: `onStatus` dafür, wie ein Job endet, `onEvent` dafür, was unterwegs mit ihm geschieht. Ohne `onStatus` wird jedes Ende gesendet, wie mit `any`, auch wenn das Formular `onEvent` setzt; eine leere Liste, `onStatus: []`, sendet keines.

`onStatus` greift, wenn ein Job endet:

- `success`, `failed` oder `aborted`, das Ergebnis des Jobs;
- `warning`, ein Job, der endete, aber [Aufmerksamkeit braucht](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (ab 7.12.0), ein Job, der mit success, warning oder failed endete und auf einem Host etwas änderte; die Nachricht nennt die geänderten Hosts;
- `abandoned` (ab 7.14.0), ein Job, den AnsibleForms verloren hat, weil sein Runner oder der Knoten, der ihn verfolgte, verschwand;
- `any`, jedes dieser Enden.

Ein abgelehnter Job ist hier kein Ende, sondern das Ereignis `reject` unten, oder `timeout`, wenn seine Genehmigung abgelaufen ist. Bis 7.13 sendet ein verwaister Job (`abandoned`) nichts.

Ab 7.14.0 umfasst `any`, oder kein `onStatus`, einen [verwaisten Job](../jobs/cleanup.html#abandoned-jobs), `failed` dagegen nicht. Seine Nachricht wird einmal gesendet, 10 Minuten oder mehr, nachdem der Job verwaist ist, und nur, wenn er es dann noch ist: Ein Job, der wieder verfolgt wird und in dieser Zeit endet, sendet stattdessen sein wirkliches Ende.

`onEvent` greift, wenn einem Job unterwegs etwas geschieht:

- `launch` und `relaunch`, wenn er startet oder neu startet;
- `approve` und `reject`, wenn über seine Genehmigung entschieden wird, und `timeout`, wenn das Timeout der Genehmigung entschied oder, ab 7.14.0, das Zeitlimit der Instanz (`APPROVAL_MAX_HOURS`);
- `delete`, wenn der Job gelöscht wird;
- `any`, jedes davon.

Eine Genehmigung in mehreren [Stufen](../forms/approval.html#approvers-and-stages) sendet `approve` einmal, wenn ihre letzte Stufe genehmigt ist. Ein Schritt eines Multistep-Formulars kann eigene `notifications` haben: Sie senden sein `launch` und wie er endete, während sich die Ereignisse seiner Genehmigung nach den `notifications` des Formulars richten.

Ein Formular, das jede Entscheidung über seine Genehmigungen und jeden Fehlschlag erfahren will, kombiniert beide:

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

## Wenn eine Nachricht nicht gehen kann

Ein Kanalname, den es nicht gibt, oder ein ausgeschalteter Chat- oder Webhook-Kanal wird übersprungen, und das Serverprotokoll sagt es. Ein ausgeschalteter Mailkanal wird nicht übersprungen: Die Mail geht stattdessen über den Standard-Mailkanal, und auch das sagt das Protokoll. Solange die **Öffentliche Root-URL** (**System > Allgemein**, Tab **Server**) leer ist, geht keine Mail hinaus. Eine Nachricht, die nicht gesendet werden kann, wird ins Protokoll geschrieben und lässt den Job nie scheitern.

Die Mails werden aus HTML-Vorlagen gebaut, die Sie durch eigene ersetzen können: siehe [Mailvorlagen](#mail-templates).

---

## Mailvorlagen

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Attribute

Die Attribute des Objekts `notifications`:

<table>
  <thead>
    <tr>
      <th>Attribut</th>
      <th>Kommentare</th>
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
          <strong>Auswahlmöglichkeiten:</strong><br>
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
          <strong>Standard:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Beispiele

Beispiele für Benachrichtigungen, in YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
