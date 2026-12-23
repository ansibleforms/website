---
layout: default
title: "Timing en einde"
parent: "Planningen"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Timing en einde
{: .no_toc }

Op een cron, op een herhalingsregel of eenmalig, en wanneer ze stopt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Voor gebruikers met `allowScheduledJobs`: wanneer een planning draait, en wanneer ze eindigt.

---

## Een planning timen

Een planning wordt op een van drie manieren getimed, gekozen onder **Timing** op haar tabblad **Planning**; de rrule is nieuw in 7.8.0.

| Timing | Draait | Zie |
|---|---|---|
| **Cron** | Terugkerend, volgens een cron-expressie in de tijdzone van de server | [Cron-expressies en tijdzone](#cron-expressions-and-time-zone) |
| **Herhalingsregel (rrule)** | Terugkerend, volgens een iCal-regel in haar eigen tijdzone | [Herhalingsregels](#recurrence-rules) |
| **Eenmalige uitvoering** | Eén keer, op een datum en tijd | [Hoe een planning draait](running.html#how-a-schedule-runs) |

Bij een cron of een rrule toont de editor de volgende drie runs, en stopt ze bij het einde van de planning. Een wijziging van de timing houdt alleen de gekozen timing: een planning die van een cron naar een rrule overgaat, verliest haar cron.

---

## Cron-expressies en tijdzone

Een terugkerende planning kan een standaard cron-expressie met 5 velden gebruiken: minuut, uur, dag van de maand, maand en dag van de week.

| Expressie | Draait |
|---|---|
| `*/15 * * * *` | Elke 15 minuten |
| `0 2 * * *` | Elke dag om 02:00 |
| `30 7 * * 1-5` | Maandag tot en met vrijdag om 07:30 |
| `0 0 1 * *` | Om middernacht op de eerste dag van elke maand |

De cron-editor beschrijft de expressie in woorden, biedt presets en toont vooraf de volgende uitvoeringen. De server weigert een expressie die hij niet kan uitvoeren, of een die nooit kan voorkomen. Meer voorbeelden, en de cron-functies die de editor niet accepteert, staan in de FAQ onder [Welke cron-expressies kan ik gebruiken?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Cron-planningen draaien in de tijdzone van de server, ingesteld met [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (standaard `UTC`), niet in de tijdzone van je profiel of je browser. De cron-editor toont de volgende uitvoeringen in diezelfde zone.

---

## Herhalingsregels

Vanaf 7.8.0 kan een terugkerende planning in plaats daarvan een iCal-herhalingsregel (rrule) gebruiken, die in een eigen tijdzone draait.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

De eerste draait elke dag om 02:00 in Brussel, de tweede elke maandag om 06:00 UTC, de derde op de laatste werkdag van elke maand om 07:30 in New York. Een regel is één regel tekst, met haar delen gescheiden door spaties:

| Deel | Wat het zegt |
|---|---|
| `DTSTART` | De eerste run, met een `TZID` (een IANA-zone zoals `Europe/Brussels`, of een offset zoals `UTC+5` of `GMT-3`), of in UTC eindigend op `Z` |
| `RRULE` | Wanneer ze zich herhaalt: `FREQ` met een `INTERVAL` van minstens 1, en `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … naar behoefte; een of meer |
| `EXRULE` | Optioneel: een regel van runs die worden overgeslagen |

De server weigert een regel die hij niet kan uitvoeren, en zegt waarom:

- geen `DTSTART`, meer dan één, of een zonder tijdzone, en `EXDATE` of `RDATE`;
- een regel zonder `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` met een getal (`5MO`), of `COUNT` samen met `UNTIL`;
- `COUNT` boven 999, een `BYxxx`-getal buiten zijn bereik (`BYHOUR` 0 tot 23, `BYSETPOS` 1 tot 366 of -366 tot -1 …), een `WKST` die geen weekdag is, een `DTSTART` of `UNTIL` die geen echte datum is (`20300230`), of een deel dat twee keer in een regel staat;
- een regel die nooit afgaat: geen run in de 50 jaar na haar `DTSTART`, zoals `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` vanaf middernacht, die alleen even uren treft.

De editor is een tekstvak: een nieuwe rrule begint als elke dag om middernacht in de tijdzone van je browser. Hij zegt meteen waarom een regel geweigerd zou worden, en toont anders haar volgende drie runs in de eigen tijdzone van de regel, of **Deze rrule heeft geen komende run meer.** als haar `UNTIL` of `COUNT` voorbij is. Een tijdstip dat een zomertijdwissel overslaat, draait wanneer de klok het bereikt (02:30 draait om 03:30 in de nacht dat de klok van 02:00 naar 03:00 gaat), zoals een cron dat doet; een tijdstip dat de klok twee keer toont, draait één keer, bij het eerste.

---

## Het einde van een planning

Vanaf 7.8.0 kan een planning die door een cron of een rrule getimed wordt, eindigen; kies onder **Eindigt** op haar tabblad **Planning** een optie.

| Eindigt | De planning eindigt |
|---|---|
| **Nooit** | Nooit: de standaard, en elke planning van vóór 7.8.0 |
| **Op een datum** | Op de gekozen datum en tijd: geen run daarna |
| **Na** … **runs** | Zodra ze in totaal zoveel jobs heeft gestart, de jobs die haar tabblad **Runs** toont; het veld zegt hoeveel tot nu toe |

**Bij het einde** wordt ze uitgezet (**Uitschakelen**, de standaard) of verwijderd (**Verwijderen**). De systeemtaak **Afgelopen planningen beëindigen** past de eindes elke minuut toe, en een planning die haar aantal runs bereikt, eindigt meteen na haar laatste. De eigen `UNTIL` of `COUNT` van een rrule geldt nog steeds; het einde komt daar bovenop.

Een eenmalige planning heeft geen einde: ze eindigt met haar run. Haar schakelaar **Verwijderen na de run**, standaard aan, verwijdert haar na haar run; uitgezet wordt de planning na haar run uitgeschakeld en met haar uitkomst bewaard.
