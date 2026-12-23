---
layout: default
title: "Zeiten und Ende"
parent: "Zeitpläne"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Zeiten und Ende
{: .no_toc }

Nach einem Cron-Ausdruck, einer Wiederholungsregel oder einmal, und wann er aufhört
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für Benutzer mit `allowScheduledJobs`: wann ein Zeitplan läuft und wann er endet.

---

## Einen Zeitplan steuern

Ein Zeitplan wird auf eine von drei Arten gesteuert, gewählt unter **Zeitsteuerung** in seinem Tab **Zeitplan**; die rrule ist neu in 7.8.0.

| Zeitsteuerung | Läuft | Siehe |
|---|---|---|
| **Cron** | Wiederkehrend, nach einem Cron-Ausdruck in der Zeitzone des Servers | [Cron-Ausdrücke und Zeitzone](#cron-expressions-and-time-zone) |
| **Wiederholungsregel (rrule)** | Wiederkehrend, nach einer iCal-Regel in ihrer eigenen Zeitzone | [Wiederholungsregeln](#recurrence-rules) |
| **Einmaliger Lauf** | Einmal, zu einem Datum und einer Uhrzeit | [Wie ein Zeitplan läuft](running.html#how-a-schedule-runs) |

Bei einem Cron oder einer rrule zeigt der Editor die nächsten drei Läufe an und beendet sie am Ende des Zeitplans. Ein Wechsel der Zeitsteuerung behält nur die gewählte: Ein Zeitplan, der von einem Cron auf eine rrule umgestellt wird, verliert seinen Cron.

---

## Cron-Ausdrücke und Zeitzone

Ein wiederkehrender Zeitplan kann einen Standard-Cron-Ausdruck mit 5 Feldern nehmen: Minute, Stunde, Tag des Monats, Monat und Wochentag.

| Ausdruck | Läuft |
|---|---|
| `*/15 * * * *` | Alle 15 Minuten |
| `0 2 * * *` | Jeden Tag um 02:00 |
| `30 7 * * 1-5` | Montag bis Freitag um 07:30 |
| `0 0 1 * *` | Um Mitternacht am ersten Tag jedes Monats |

Der Cron-Editor beschreibt den Ausdruck in Worten, bietet Vorlagen und zeigt eine Vorschau der nächsten Läufe. Der Server lehnt einen Ausdruck ab, den er nicht ausführen kann oder der nie eintreten kann. Weitere Beispiele und die Cron-Funktionen, die der Editor nicht akzeptiert, stehen in der FAQ unter [Welche Cron-Ausdrücke kann ich verwenden?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Cron-Zeitpläne laufen in der Zeitzone des Servers, gesetzt mit [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (Standard `UTC`), nicht in der Zeitzone Ihres Profils oder Ihres Browsers. Der Cron-Editor zeigt die nächsten Läufe in derselben Zone an.

---

## Wiederholungsregeln

Ab 7.8.0 kann ein wiederkehrender Zeitplan stattdessen eine iCal-Wiederholungsregel (rrule) nehmen, die in einer eigenen Zeitzone läuft.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

Die erste läuft jeden Tag um 02:00 in Brüssel, die zweite jeden Montag um 06:00 UTC, die dritte am letzten Werktag jedes Monats um 07:30 in New York. Eine Regel ist eine Zeile, ihre Teile durch Leerzeichen getrennt:

| Teil | Was er sagt |
|---|---|
| `DTSTART` | Der erste Lauf, mit einer `TZID` (eine IANA-Zone wie `Europe/Brussels` oder ein Offset wie `UTC+5` oder `GMT-3`), oder in UTC mit `Z` am Ende |
| `RRULE` | Wann er sich wiederholt: `FREQ` mit einem `INTERVAL` von mindestens 1, und `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … nach Bedarf; eine oder mehrere |
| `EXRULE` | Optional: eine Regel für Läufe, die ausgelassen werden |

Der Server lehnt eine Regel ab, die er nicht ausführen kann, und sagt, warum:

- kein `DTSTART`, mehr als eines oder eines ohne Zeitzone, sowie `EXDATE` oder `RDATE`;
- eine Regel ohne `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` mit einer Zahl (`5MO`) oder `COUNT` zusammen mit `UNTIL`;
- `COUNT` über 999, eine `BYxxx`-Zahl außerhalb ihres Bereichs (`BYHOUR` 0 bis 23, `BYSETPOS` 1 bis 366 oder -366 bis -1 …), ein `WKST`, das kein Wochentag ist, ein `DTSTART` oder `UNTIL`, das kein echtes Datum ist (`20300230`), oder ein Teil, der in einer Regel zweimal vorkommt;
- eine Regel, die nie auslöst: kein Lauf in den 50 Jahren nach ihrem `DTSTART`, etwa `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` ab Mitternacht, das nur gerade Stunden trifft.

Der Editor ist ein Textfeld: Eine neue rrule beginnt als jeden Tag um Mitternacht in der Zeitzone Ihres Browsers. Er sagt sofort, warum eine Regel abgelehnt würde, und zeigt sonst ihre nächsten drei Läufe in der eigenen Zeitzone der Regel, oder **Diese rrule hat keinen kommenden Lauf.**, wenn ihr `UNTIL` oder `COUNT` vorbei ist. Eine Uhrzeit, die eine Sommerzeitumstellung überspringt, läuft, wenn die Uhr sie erreicht (02:30 läuft um 03:30 in der Nacht, in der die Uhr von 02:00 auf 03:00 springt), wie bei einem Cron; eine Uhrzeit, die die Uhr zweimal zeigt, läuft einmal, beim ersten Mal.

---

## Das Ende eines Zeitplans

Ab 7.8.0 kann ein Zeitplan, der von einem Cron oder einer rrule gesteuert wird, enden; wählen Sie unter **Endet** in seinem Tab **Zeitplan** eine Option.

| Endet | Der Zeitplan endet |
|---|---|
| **Nie** | Nie: der Standard, und jeder Zeitplan von vor 7.8.0 |
| **An einem Datum** | Zum gewählten Datum und zur gewählten Uhrzeit: kein Lauf danach |
| **Nach** … **Läufen** | Sobald er insgesamt so viele Jobs gestartet hat, die sein Tab **Läufe** auflistet; das Feld zeigt, wie viele es bisher sind |

**Wenn er endet**, wird er ausgeschaltet (**Deaktivieren**, der Standard) oder gelöscht (**Entfernen**). Die Systemaufgabe **Abgelaufene Zeitpläne beenden** wendet die Enden jede Minute an, und ein Zeitplan, der seine Anzahl an Läufen erreicht, endet direkt nach seinem letzten. Das eigene `UNTIL` oder `COUNT` einer rrule gilt weiterhin; das Ende kommt noch hinzu.

Ein einmaliger Zeitplan hat kein Ende: Er endet mit seinem Lauf. Sein Schalter **Nach dem Lauf entfernen**, standardmäßig an, löscht ihn nach seinem Lauf; ausgeschaltet wird der Zeitplan nach seinem Lauf deaktiviert und mit seinem Ergebnis behalten.
