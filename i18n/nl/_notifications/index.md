---
layout: default
title: "Wat er verstuurd wordt"
nav_order: 1
permalink: /notifications/
translated_from: d1b166d8b1dfcd52317b257df2b7c905e52b3bd1
---

# Wat er verstuurd wordt
{: .no_toc }

Elk bericht dat AnsibleForms verstuurt, wanneer, en aan wie
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Berichten over jobs

Een formulier kan mensen laten weten hoe zijn jobs verlopen. Zijn meldingen sturen updates per mail, Slack, Microsoft Teams, Telegram of een webhook: als een job met een bepaalde status eindigt, of als er iets met hem gebeurt, zoals zijn start of zijn goedkeuring. Een mislukte nachtelijke patchrun kan het operationsteam mailen en in hun Teams-kanaal posten, terwijl een geslaagde run stil blijft. Zie [Jobmeldingen](jobs.html).

---

## Goedkeuringsverzoeken

Een job die een goedkeuring nodig heeft, vraagt erom. De `approval` van het formulier noemt de mailadressen en kanalen die gevraagd worden, per fase als de goedkeuring er meerdere heeft, en elke fase wordt gevraagd zodra ze begint. Vanaf 7.12.0 bevat het bericht **Goedkeuren** en **Afwijzen**, die de beoordeling van de job in AnsibleForms openen met die keuze klaar, zodat een goedkeurder in twee klikken beslist vanuit een mail of een chat; met een Slack-app stemt hij in Slack zelf. Zodra de fase beslist is, krijgen Slack en Teams een kort vervolgbericht met wie haar besliste en wanneer; het bericht van Telegram of een Slack-app wordt bewerkt om dat te melden. Zie [Goedkeuringsverzoeken](approvals.html).

---

## In de app

Sommige meldingen verlaten AnsibleForms nooit. De bel in de kopbalk telt wat op je wacht, zoals een job die op je goedkeuring wacht, een gepauzeerde job of een mislukte pull van een repository; hij volgt je rollen en heeft geen instelling nodig. Bureaubladmeldingen verschijnen in je browser als een job die je startte eindigt of als een job op je goedkeuring wacht; je zet ze aan onder **Profiel > Meldingen**. Zie [In de app](in-the-app.html).

---

## Waarheen het gestuurd wordt

Mails en chatberichten gaan via de [meldingskanalen](../notification-channels.html) die een admin toevoegt onder **Verbindingen > Meldingen**: mailservers, Microsoft 365, Slack, Microsoft Teams, Telegram en webhooks. Een formulier noemt een kanaal bij zijn naam, zodat de webhook of het wachtwoord van een kanaal op één plek verandert. Kanalen kunnen ook in een repository of in de config seed staan, beschreven in [Als code](as-code.html).

Een bericht dat niet verstuurd kan worden, wordt in het log geschreven. Het laat nooit een job of een goedkeuring mislukken. De mails over jobs en goedkeuringen hebben de **Publieke root URL** nodig (**Systeem > Algemeen**, tabblad **Server**): zolang die leeg is, wordt er geen verstuurd.
