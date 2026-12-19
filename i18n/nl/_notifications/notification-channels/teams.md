---
layout: default
title: Microsoft Teams
parent: Meldingskanalen
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Een kaart in een Teams-kanaal, via een Workflows-webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## De webhook maken

Teams plaatst via een Workflows-webhook van het kanaal:

1. Open in Teams, bij het kanaal, **...** > **Workflows**.
2. Kies **Post to a channel when a webhook request is received**, geef het een naam en bevestig team en kanaal.
3. Kopieer de URL die de workflow toont zodra hij gemaakt is.

---

## Het kanaal

Onder **Verbindingen > Meldingen**: **Meldingskanaal toevoegen** met het type **Microsoft Teams**. De stap **Webhook** heeft één veld:

| Veld | Betekenis |
|---|---|
| Webhook | De URL van de Workflows-webhook. |

Het adres is het geheim waarmee iedereen in het kanaal kan plaatsen: het wordt versleuteld opgeslagen en na het opslaan nooit meer getoond.

In een repository of in de config seed is het kanaal `type: teams` met `webhook_url: ${TEAMS_WEBHOOK}`; zie [Als code](../notifications/as-code.html).

---

## Wat het plaatst

Een Adaptive Card met de titel vet, de tekst en knoppen:

| Wat | Knoppen |
|---|---|
| Een [jobmelding](../notifications/jobs.html) | Eén naar de job |
| Een [goedkeuringsverzoek](../notifications/approvals.html) | **Goedkeuren**, **Afwijzen** en **Job openen** (vanaf 7.12.0) |
| Een beslist fase | Eén kort vervolgbericht, "Job 42: approved by maria at 10:42", met een knop naar de job (vanaf 7.12.0) |

**Goedkeuren** en **Afwijzen** openen het beoordelingsvenster van de job in AnsibleForms met die keuze; de stem is daar nog een klik. Zonder **Publieke root URL** hebben de berichten geen knoppen.

Een geplaatste kaart kan niet meer veranderen: wat er van een goedkeuring werd, komt als vervolgbericht.

---

## Testen

**Test versturen**, op de pagina van het kanaal of in het rijmenu, plaatst een testbericht in het kanaal: zie [Een kanaal testen](testing.html).
