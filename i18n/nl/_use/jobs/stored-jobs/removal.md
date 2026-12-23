---
layout: default
title: "Wanneer hij verwijderd wordt"
parent: "Opgeslagen jobs"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Wanneer hij verwijderd wordt
{: .no_toc }

Op een datum, na een aantal dagen zonder gebruik, of nooit
{: .fs-6 .fw-300 }

---

Voor gebruikers die jobs opslaan, en voor de admin die een limiet voor allemaal instelt.

Elke opgeslagen job zegt wanneer hij verwijderd wordt: nooit, op een datum, of zodra hij een aantal dagen ongebruikt is.

| Keuze | Wat het doet |
|---|---|
| **Nooit** | Bewaart hem tot iemand hem verwijdert. Niet aangeboden zolang `STORED_JOB_UNUSED_DAYS` is ingesteld |
| **Op een datum** | Verwijdert hem op die datum |
| **Indien ongebruikt N dagen** | Verwijdert hem zodra er zoveel dagen geen job mee gestart is |

Een admin kan [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) instellen (**Instellingen > Systeem > Algemeen**, tabblad **Bewaartermijn**). Dan verwijdert deze instelling elke opgeslagen job die zoveel dagen ongebruikt bleef, de eigen dagen van een opgeslagen job kunnen alleen minder zijn, het Store-dialoogvenster begint ermee, en een job die op een datum verwijderd wordt, wordt ook verwijderd zodra hij zo lang ongebruikt is. De dagen tellen vanaf het laatste gebruik of, voor een opgeslagen job die nooit gebruikt is, vanaf het opslaan. De standaardwaarde, 0, verwijdert nooit een opgeslagen job alleen omdat hij ongebruikt is.

De [systeemtaak](../system-tasks.html) **Opgeslagen jobs opruimen** verwijdert ze, standaard elke dag om 04:00 (in `LOG_TZ`), op wat het eerst komt: hun datum of hun dagen.
