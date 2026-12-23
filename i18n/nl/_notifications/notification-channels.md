---
layout: default
title: "Kanalen"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# Meldingskanalen
{: .no_toc }

Mail, Slack, Teams, Telegram en webhooks: waar berichten heen gaan
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wat een kanaal is

Een meldingskanaal is één plek waar AnsibleForms een bericht naartoe kan sturen: een mailserver, een Slack-kanaal, een Microsoft Teams-kanaal, een Telegram-chat of elk webadres dat JSON aanneemt. Een admin voegt de kanalen één keer toe, en formulieren noemen ze daarna in hun `notifications` en hun `approval` met `channels:`. Een nachtelijk patchformulier kan `ops-teams` noemen, en als de Teams-webhook verandert, wijzig je die op dat ene kanaal, niet in elk formulier.

Een bericht dat niet verstuurd kan worden, wordt in de log geschreven. Het laat nooit de job of de goedkeuring mislukken waar het over ging.

---

## De typen

Elk kanaal heeft één type, gekozen als je het maakt. Elk type heeft hier een eigen pagina:

- [Mail](notification-channels/mail.html): mail via een SMTP-server, de meest gebruikte keuze voor goedkeuringsverzoeken.
- [Microsoft 365](notification-channels/microsoft-365.html): mail via Microsoft 365 met een app-registratie in plaats van een wachtwoord, vanaf 7.6.0.
- [Slack](notification-channels/slack.html): een bericht in een Slack-kanaal, via een inkomende webhook of, vanaf 7.12.0, een Slack-app.
- [Microsoft Teams](notification-channels/teams.html): een kaart in een Teams-kanaal, via een Workflows-webhook.
- [Telegram](notification-channels/telegram.html): een bericht van een bot in een Telegram-chat.
- [Webhook](notification-channels/webhook.html): een JSON-verzoek naar elk HTTP-endpoint, zoals een ticketsysteem, opgebouwd uit een template.

Vanaf 7.12.0 bevat een goedkeuringsverzoek naar Slack, Teams, Telegram of per mail naast de link naar de job ook **Goedkeuren** en **Afwijzen**. Zie [Goedkeuringsverzoeken](notifications/approvals.html).

---

## Een kanaal toevoegen

Kanalen staan onder **Verbindingen > Meldingen**. De lijst toont van elk kanaal of het is ingeschakeld, de naam, het type en de beschrijving; de standaardmailserver heeft een pilletje **Standaard** na zijn type.

**Meldingskanaal toevoegen** opent een dialoogvenster in stappen. Eerst het **Kanaal**: zijn naam, die formulieren in `channels:` schrijven, en een optionele beschrijving. Dan het **Type**, dat later niet meer kan veranderen. De volgende stappen hangen af van het type en worden op zijn pagina uitgelegd: een mailkanaal vraagt om zijn referentie en zijn afzender, een Slack-kanaal om zijn bezorging, en dan zijn webhook of zijn Slack-app, een Teams-kanaal om zijn webhook, een Telegram-kanaal om zijn bot, een webhook om zijn endpoint en zijn inhoud.

Eenmaal gemaakt opent een rij de eigen pagina van het kanaal, met de andere stappen als tabbladen na **Details**, en rechtsboven **Test versturen**, **Verwijderen** en **Opslaan**. Op **Details** zet de schakelaar **Ingeschakeld** het kanaal aan of uit; een uitgeschakeld kanaal wordt overgeslagen en het log meldt het. Een mailkanaal heeft daar ook de schakelaar **Standaard**; die gaat alleen uit als je een ander kanaal de standaard maakt. Beide worden vastgelegd met **Opslaan**. Het rijmenu biedt dezelfde acties: **Bewerken**, **Inschakelen** of **Uitschakelen**, **Als standaard instellen** voor mail, **Test versturen** en **Verwijderen**.

---

## Wie kanalen mag wijzigen

Admins, en gebruikers met de rolinstelling `showConnectionsSettings`. Zo'n gebruiker kan geen referentie kiezen die alleen een admin mag noemen (zie [Wie een referentie mag wijzigen](credentials.html#who-may-change-a-credential)). Als hij wijzigt waarheen een kanaal verstuurt, zoals het adres van een webhook of een Telegram Bot API-adres, verliest het kanaal de referentie die het noemde, tenzij hij in dezelfde wijziging er een kiest, zodat een token nooit ergens nieuw heen gaat zonder dat iemand ervoor kiest. Bij een mailkanaal dat via Microsoft 365 verstuurt, mag alleen een admin **Mail afzender** en **Verzenden via** wijzigen.

Een kanaal dat in de [config seed](seed/) is gedeclareerd, is op deze pagina alleen-lezen en kan nog steeds worden getest. Kanalen kunnen ook in een repository staan; zie [Als code](notifications/as-code.html).
