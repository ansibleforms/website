---
layout: default
title: "Webhook"
parent: "Kanalen"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Een JSON-verzoek naar elk HTTP-endpoint, opgebouwd uit een template
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarvoor het dient

Een webhookkanaal stuurt een JSON-verzoek naar elk webadres: een ticketsysteem, een chat die geen Slack of Teams is, of een eigen script. Met een template bepaal je hoe de JSON eruitziet, zodat de ontvangende kant de velden krijgt die hij verwacht. Een nachtelijk patchformulier kan een ticket openen in je servicedesk als zijn run mislukt, door een webhookkanaal in zijn meldingen te noemen.

---

## Het toevoegen

Onder **Verbindingen > Meldingen**, **Meldingskanaal toevoegen**, geef je het een naam zoals `servicedesk` en kies je het type **Webhook**. Er volgen drie stappen:

- **Referenties**: het **Bearer-token**, een **api**-referentie uit [Verbindingen > Referenties](../credentials.html) waarvan het wachtwoord wordt verstuurd als `Authorization: Bearer <password>`. Laat het leeg als het endpoint geen token nodig heeft.
- **Endpoint**: de **Url** waarheen het verzoek gaat, de **Methode**, standaard `POST` of `PUT`, en **Het TLS-certificaat controleren**, standaard aan. Zet de controle alleen uit voor een endpoint met een zelfondertekend certificaat.
- **Inhoud**: extra **Headers** als JSON-object, zoals `{ "X-Source": "ansibleforms" }`, en de **Inhoud**, de JSON-template van de body. Laat de inhoud leeg om de standaardinhoud hieronder te versturen.

Het endpoint heeft 10 seconden om met een successtatus te antwoorden; anders zegt het log waarom het mislukte, en het verzoek wordt niet opnieuw verstuurd.

---

## De template

{% raw %}
De inhoud is JSON met placeholders tussen dubbele accolades, die voor elk bericht worden ingevuld:

- `{{title}}` en `{{text}}`: de titel en de tekst van de melding.
- `{{status}}` en `{{event}}`: de status van de job, zoals `failed`, en het event, zoals `approval`.
- `{{statusMessage}}`: waarom de job [aandacht vraagt](../jobs/statuses.html#a-job-that-needs-attention) als zijn status `warning` is; anders leeg (vanaf 7.8.0).
- `{{jobId}}`, `{{form}}` en `{{user}}`: het id van de job, zijn formulier en de gebruiker die hem startte.
- `{{link}}`: de link naar de job.
- `{{approveLink}}` en `{{rejectLink}}`: voor een goedkeuringsverzoek de [links Goedkeuren en Afwijzen](../notifications/approvals.html#deciding-from-the-message); anders leeg (vanaf 7.12.0).

Een placeholder die een hele JSON-string is, zoals `"{{text}}"`, wordt vervangen door de waarde als JSON. Binnen een langere string wordt de tekst ervan voor JSON ge-escapet. Een placeholder die de app niet kent, blijft staan zoals hij geschreven is. Een lege inhoud verstuurt deze template:

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## Als code

In een repository of in de config seed noemt het kanaal zijn referentie:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Zie [Als code](../notifications/as-code.html).

---

## Testen

**Test versturen**, op de pagina van het kanaal of in het rijmenu, stuurt een testverzoek naar het endpoint. De test gebruikt het kanaal zoals het is opgeslagen, dus sla je wijzigingen eerst op, en hij werkt ook op een uitgeschakeld kanaal. Als hij mislukt, zegt het dialoogvenster waarom.
