---
layout: default
title: "Registrazione"
parent: "Variabili d'ambiente"
nav_order: 7
translated_from: dda83db4e85c4ea13b4edf1283284346b821aa0a
---

# Registrazione
{: .no_toc }

Livelli di log, file, syslog e colori della console
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Modificale per regolare quanto si registra, dove vanno i file di log, o per mostrare gli orari nel tuo fuso orario.

---

## Esempio

Registra di più, nei file e nella console, e scrivi gli orari del log nell'ora di Amsterdam. Nel `.env` del progetto compose:

```bash
LOG_LEVEL=info
LOG_TZ=Europe/Amsterdam
```

Dalla 7.14.0 la console segue `LOG_LEVEL`, come i file. Fino alla 7.13 aveva un proprio livello, `LOG_CONSOLE_LEVEL`, che non viene più letto.

---

## Syslog

I server syslog non si configurano più qui: aggiungili in **Impostazioni > Connessioni > Syslog**, vedi [Log](../production/logs.html#syslog). Le variabili `LOG_SYSLOG_*` qui sotto sono deprecate dalla 7. Il primo avvio che trova `LOG_SYSLOG_HOST` impostata le importa una volta come server syslog `syslog`, che riceve il log del server, e da quel momento le ignora.

---

## Variabili

Ogni variabile di questo gruppo, con il suo tipo, il valore predefinito e la descrizione:

{% include env_vars_table.html group="logging" %}
