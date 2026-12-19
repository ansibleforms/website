---
layout: default
title: Microsoft Teams
parent: Meldingskanalen
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

Een kaart in een Teams-kanaal, via een Workflows-webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarvoor het dient

Een Microsoft Teams-kanaal post kaarten in één kanaal van een team, bijvoorbeeld het kanaal Algemeen van het operationsteam: een mislukte nachtelijke patchrun, of een goedkeuringsverzoek met knoppen. AnsibleForms post via een Workflows-webhook, een geheim adres dat Teams je voor dat kanaal geeft, zodat Teams AnsibleForms nooit hoeft te bereiken.

---

## De webhook maken in Teams

De webhook is een workflow van het kanaal:

1. Open in Teams op het kanaal **...** en kies **Workflows**.
2. Kies **Post to a channel when a webhook request is received**, geef hem een naam, en bevestig het team en het kanaal.
3. Kopieer de URL die de workflow toont zodra hij gemaakt is.

Elk Teams-kanaal heeft een eigen workflow nodig: voor twee kanalen voeg je twee workflows en twee kanalen toe in AnsibleForms.

---

## Het toevoegen

Onder **Verbindingen > Meldingen**, **Meldingskanaal toevoegen**, geef je het een naam zoals `ops-teams` en kies je het type **Microsoft Teams**. De stap **Webhook** vraagt om één ding, de **Webhook**: plak de URL die je kopieerde.

Iedereen die dat adres heeft, kan in je kanaal posten, dus AnsibleForms behandelt het als een geheim: het wordt versleuteld opgeslagen en na het opslaan nooit meer getoond. Om het te wijzigen, plak je een nieuw adres.

---

## Wat het post

Elk bericht is een Adaptive Card met zijn titel vet, zijn tekst, en knoppen eronder:

- Een [jobmelding](../notifications/jobs.html) heeft één knop, naar de job.
- Een [goedkeuringsverzoek](../notifications/approvals.html) heeft vanaf 7.12.0 **Goedkeuren**, **Afwijzen** en **Job openen**. Goedkeuren en Afwijzen openen de beoordeling van de job in AnsibleForms met die keuze klaar; de goedkeurder bevestigt daar nog, na aanmelding als dat nodig is. Teams kan geen stem in de kaart zelf aannemen zonder een bot die Microsoft op een publiek adres aanroept, wat AnsibleForms niet nodig heeft.
- Als een goedkeuringsfase beslist is, komt er een korte vervolgkaart, zoals "Job 42: approved by maria at 10:42", met een knop naar de job (vanaf 7.12.0). Een geposte kaart kan niet worden gewijzigd, dus via de vervolgkaart hoort het kanaal de uitkomst.

Zonder **Publieke root URL** (**Systeem > Algemeen**, tabblad **Server**) hebben de kaarten geen knoppen, omdat er geen adres is om naar te linken.

---

## Als code

In een repository of in de config seed komt de webhook uit een omgevingsvariabele, zodat hij nooit in git staat:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Zie [Als code](../notifications/as-code.html).

---

## Testen

**Test versturen**, op de pagina van het kanaal of in het rijmenu, post een testkaart in het Teams-kanaal. De test gebruikt het kanaal zoals het is opgeslagen, dus sla je wijzigingen eerst op, en hij werkt ook op een uitgeschakeld kanaal. Als hij mislukt, zegt het dialoogvenster waarom.
