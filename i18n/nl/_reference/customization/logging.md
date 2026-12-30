---
layout: default
title: "Logging"
parent: "Omgevingsvariabelen"
nav_order: 7
translated_from: dda83db4e85c4ea13b4edf1283284346b821aa0a
---

# Logging
{: .no_toc }

Logniveaus, bestanden, syslog en consolekleuren
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Wijzig deze om aan te passen hoeveel er wordt gelogd, waar de logbestanden terechtkomen, of om tijdstempels in je eigen tijdzone te tonen.

---

## Voorbeeld

Log meer, in de bestanden en op de console, en schrijf de tijdstempels van het log in Amsterdamse tijd. In de `.env` van het compose-project:

```bash
LOG_LEVEL=info
LOG_TZ=Europe/Amsterdam
```

Vanaf 7.14.0 volgt de console `LOG_LEVEL`, net als de bestanden. Tot en met 7.13 had ze een eigen niveau, `LOG_CONSOLE_LEVEL`, dat niet meer wordt gelezen.

---

## Syslog

Syslogservers worden hier niet meer geconfigureerd: voeg ze toe onder **Instellingen > Verbindingen > Syslog**, zie [Logs](../production/logs.html#syslog). De variabelen `LOG_SYSLOG_*` hieronder zijn sinds 7 verouderd. De eerste start die `LOG_SYSLOG_HOST` ingesteld vindt, importeert ze eenmaal als de syslogserver `syslog`, die het serverlog ontvangt, en negeert ze vanaf dan.

---

## Variabelen

Elke variabele van deze groep, met het type, de standaardwaarde en de beschrijving:

{% include env_vars_table.html group="logging" %}
