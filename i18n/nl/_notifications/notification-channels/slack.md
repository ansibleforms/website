---
layout: default
title: Slack
parent: Meldingskanalen
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Een bericht in een Slack-kanaal, via een inkomende webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De webhook maken

Slack plaatst via een inkomende webhook van een Slack-app:

1. Op [api.slack.com/apps](https://api.slack.com/apps): **Create New App** (from scratch) in je workspace.
2. Zet onder **Incoming Webhooks** **Activate Incoming Webhooks** aan.
3. **Add New Webhook to Workspace**, kies het kanaal en sta het toe.
4. Kopieer de webhook-URL, `https://hooks.slack.com/services/...`.

---

## Het kanaal

Onder **Verbindingen > Meldingen**: **Meldingskanaal toevoegen** met het type **Slack**. De stap **Webhook** heeft één veld:

| Veld | Betekenis |
|---|---|
| Webhook | De URL van de inkomende webhook. |

Het adres is het geheim waarmee iedereen in het kanaal kan plaatsen: het wordt versleuteld opgeslagen en na het opslaan nooit meer getoond.

In een repository of in de config seed is het kanaal `type: slack` met `webhook_url: ${SLACK_WEBHOOK}`; zie [Als code](../notifications/as-code.html).

---

## Wat het plaatst

Een bericht met de titel vet, de tekst en knoppen:

| Wat | Knoppen |
|---|---|
| Een [jobmelding](../notifications/jobs.html) | Eén naar de job |
| Een [goedkeuringsverzoek](../notifications/approvals.html) | **Goedkeuren**, **Afwijzen** en **Job openen** (vanaf 7.12.0) |
| Een beslist fase | Eén kort vervolgbericht, "Job 42: approved by maria at 10:42", met een knop naar de job (vanaf 7.12.0) |

**Goedkeuren** en **Afwijzen** openen het beoordelingsvenster van de job in AnsibleForms met die keuze; de stem is daar nog een klik. Zonder **Publieke root URL** hebben de berichten geen knoppen.

Een bericht via een inkomende webhook kan evenmin veranderen: wat er van een goedkeuring werd, komt als vervolgbericht.

---

## Testen

**Test versturen**, op de pagina van het kanaal of in het rijmenu, plaatst een testbericht in het kanaal: zie [Een kanaal testen](testing.html).
