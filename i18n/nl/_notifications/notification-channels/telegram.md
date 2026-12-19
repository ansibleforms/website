---
layout: default
title: Telegram
parent: Meldingskanalen
nav_order: 3
translated_from: e5901e558d29fbb2fcd9d548dc4babcfe7c96fdd
---

# Telegram
{: .no_toc }

Een bericht van een bot in een Telegram-chat, -groep of -kanaal
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Waarvoor het dient

Een Telegram-kanaal laat een bot van jou posten in een Telegram-chat, -groep of -kanaal, bijvoorbeeld de groep van de wachtdienst: een mislukte nachtelijke patchrun, of een goedkeuringsverzoek met zijn links. AnsibleForms roept de Bot API van Telegram aan; Telegram hoeft AnsibleForms nooit te bereiken.

---

## Wat je eerst nodig hebt

Een bot en de id van de chat waarin hij post:

1. Praat in Telegram met **@BotFather**, stuur `/newbot` en beantwoord zijn vragen. Hij antwoordt met het token van de bot, zoals `123456789:AAE...`.
2. Voeg de bot toe aan de groep of het kanaal waarin hij moet posten. Maak hem in een kanaal admin met het recht om berichten te posten.
3. Zoek de id van de chat: stuur een bericht in de groep, open dan `https://api.telegram.org/bot<token>/getUpdates` in een browser en lees `chat.id` in het antwoord. De id van een groep of een kanaal is een negatief getal, zoals `-1001234567890`.

Bewaar in AnsibleForms het token in een referentie: onder [Verbindingen > Referenties](../credentials.html) maak je een **api**-referentie waarvan het wachtwoord het bottoken is.

---

## Het toevoegen

Onder **Verbindingen > Meldingen**, **Meldingskanaal toevoegen**, geef je het een naam zoals `oncall-telegram` en kies je het type **Telegram**. Er volgen twee stappen:

- **Referenties**: het **Bottoken**, de api-referentie die je maakte.
- **Bot**: de **Chat-id** waarin de bot post, en het **Bot API-adres**, dat je leeg laat tenzij je een eigen Bot API-server draait; leeg betekent `api.telegram.org`.

---

## Wat het post

Elk bericht heeft zijn titel vet, zijn tekst, en links eronder:

- Een [jobmelding](../notifications/jobs.html) heeft een link naar de job.
- Een [goedkeuringsverzoek](../notifications/approvals.html) heeft vanaf 7.12.0 **Goedkeuren**, **Afwijzen** en **Job openen** als links in de tekst. Goedkeuren en Afwijzen openen de beoordeling van de job in AnsibleForms met die keuze klaar; de goedkeurder bevestigt daar nog. Het zijn links en geen knoppen, omdat Telegram knoppen weigert naar adressen die het ongeldig vindt, zoals een intranetnaam, en dan het hele bericht laat vallen.
- Anders dan bij Slack en Teams kan een Telegram-bericht worden bewerkt: vanaf 7.12.0 wordt het goedkeuringsverzoek zelf bij elke stem bijgewerkt, zoals "Approved by maria at 10:42. 1 of 2 approvals.", en verliest het zijn links Goedkeuren en Afwijzen zodra de fase beslist is.

Zonder **Publieke root URL** (**Systeem > Algemeen**, tabblad **Server**) hebben de berichten geen links.

---

## Als code

In een repository of in de config seed noemt het kanaal zijn referentie:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Zie [Als code](../notifications/as-code.html).

---

## Testen

**Test versturen**, op de pagina van het kanaal of in het rijmenu, laat de bot een testbericht in de chat posten. De test gebruikt het kanaal zoals het is opgeslagen, dus sla je wijzigingen eerst op, en hij werkt ook op een uitgeschakeld kanaal. Als hij mislukt, zegt het dialoogvenster waarom.
