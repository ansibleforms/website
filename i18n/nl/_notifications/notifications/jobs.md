---
layout: default
title: "Jobmeldingen"
nav_order: 2
redirect_from:
  - /forms/notifications.html
  - /notification-channels/in-a-form.html
translated_from: 60a2ba709a6dae4ebbb91cbe3ecc7554ffde5c17
---

# Jobmeldingen
{: .no_toc }

Een mail of chatbericht als een job eindigt of er iets mee gebeurt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarvoor ze dienen

Een formulier kan mensen laten weten hoe zijn jobs verlopen. Een nachtelijk patchformulier kan bijvoorbeeld stil blijven als alles goed gaat, en in het Teams-kanaal van het operationsteam posten, en hen mailen, zodra een run mislukt. Alles staat in de `notifications` van het formulier, zodat elk formulier zelf bepaalt wie erover hoort en wanneer.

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

## Wie erover hoort

`recipients` zijn mailadressen: elk krijgt een mail. `channels` zijn de namen van [meldingskanalen](../notification-channels.html) die een admin toevoegde onder **Verbindingen > Meldingen**: Slack, Microsoft Teams, Telegram of een webhook, die elk een kort bericht krijgen met het formulier, de job en wat er gebeurde, en een link naar de job. Een formulier heeft een van de twee nodig, of beide.

Een mailkanaal mag ook in `channels` staan. De mail aan de `recipients` gaat dan via die server in plaats van de standaardserver, wat past bij een formulier waarvan de mails via een bepaalde relay moeten vertrekken. Zonder `recipients` verstuurt een mailkanaal niets.

De mail over een beëindigde job bevat de uitvoer van de job; de chatkanalen en webhooks krijgen alleen het korte bericht.

---

## Wanneer het verstuurd wordt

Twee lijsten zeggen wanneer: `onStatus` voor hoe een job eindigt, `onEvent` voor wat er onderweg mee gebeurt. Zonder `onStatus` wordt elk einde verstuurd, zoals bij `any`, ook als het formulier `onEvent` instelt; een lege lijst, `onStatus: []`, verstuurt er geen.

`onStatus` gaat af als een job eindigt:

- `success`, `failed` of `aborted`, de uitkomst van de job;
- `warning`, een job die eindigde maar [aandacht vraagt](../jobs/statuses.html#a-job-that-needs-attention);
- `changed` (vanaf 7.12.0), een job die eindigde in success, warning of failed en iets op een host veranderde; het bericht noemt de hosts die hij veranderde;
- `abandoned` (vanaf 7.14.0), een job die AnsibleForms kwijtraakte, omdat zijn runner of de node die hem volgde wegviel;
- `any`, elk van deze eindes.

Een afgewezen job is hier geen einde maar de gebeurtenis `reject` hieronder, of `timeout` als zijn goedkeuring een time-out had. Tot en met 7.13 verstuurt een job met status `abandoned` niets.

Vanaf 7.14.0 omvat `any`, of geen `onStatus`, ook een [verlaten job](../jobs/cleanup.html#abandoned-jobs), en `failed` niet. Het bericht wordt één keer verstuurd, 10 minuten of meer nadat de job werd verlaten, en alleen als hij dat dan nog is: een job die weer wordt gevolgd en in die tijd eindigt, verstuurt in plaats daarvan zijn echte einde.

`onEvent` gaat af als er onderweg iets met een job gebeurt:

- `launch` en `relaunch`, als hij start of opnieuw start;
- `approve` en `reject`, als zijn goedkeuring beslist is, en `timeout`, als de time-out van de goedkeuring haar besliste of, vanaf 7.14.0, de tijdslimiet van de instantie (`APPROVAL_MAX_HOURS`);
- `delete`, als de job wordt verwijderd;
- `any`, elk daarvan.

Een goedkeuring in meerdere [fasen](../forms/approval.html#approvers-and-stages) verstuurt `approve` één keer, als haar laatste fase is goedgekeurd. Een stap van een multistep-formulier kan eigen `notifications` hebben: die versturen zijn `launch` en hoe hij eindigde, terwijl de gebeurtenissen van zijn goedkeuring de `notifications` van het formulier volgen.

Een formulier dat over elke beslissing op zijn goedkeuringen wil horen, en over mislukkingen, combineert beide:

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

## Als een bericht niet weg kan

Een kanaalnaam die niet bestaat, of een chat- of webhookkanaal dat uitgeschakeld is, wordt overgeslagen, en het serverlog meldt het. Een mailkanaal dat uitgeschakeld is, wordt niet overgeslagen: de mail gaat in plaats daarvan via het standaardmailkanaal, en ook dat meldt het log. Er gaat geen mail uit zolang de **Publieke root URL** (**Systeem > Algemeen**, tabblad **Server**) leeg is. Een bericht dat niet verstuurd kan worden, wordt in het log geschreven en laat de job nooit mislukken.

De mails worden opgebouwd uit HTML-templates die je door eigen templates kunt vervangen: zie [Mailtemplates](#mail-templates).

---

## Mailtemplates

{% assign help = site.data.help %}
{% assign formsyaml = help | where: "link", "forms" | first %}
{% assign form_object = formsyaml.help | where: "name", "Form" | first %}
{% assign notifications_object = form_object.help | where: "name", "Notifications" | first %}

{{ notifications_object.description | markdownify }}

---

## Attributen

De attributen van het object `notifications`:

<table>
  <thead>
    <tr>
      <th>Attribuut</th>
      <th>Opmerkingen</th>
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
          <strong>Keuzes:</strong><br>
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
          <strong>Standaard:</strong><br>
          <span>{{ var.default }}</span>
        </div>   
        {% endif %}
      </td>
    </tr>
    {% endfor %}
  </tbody>
</table>

---

## Voorbeelden

Voorbeelden van meldingen, in YAML:

{% for example in notifications_object.examples %}
### {{ forloop.index }}) {{ example.name }}

{% if example.description %}{{ example.description | markdownify }}{% elsif example.short %}{{ example.short }}{% else %}The definition, in YAML:{% endif %}

```yaml
{{ example.code }}
```
{% endfor %}
