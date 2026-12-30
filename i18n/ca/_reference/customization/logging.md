---
layout: default
title: "Registre"
parent: "Variables d'entorn"
nav_order: 7
translated_from: dda83db4e85c4ea13b4edf1283284346b821aa0a
---

# Registre
{: .no_toc }

Nivells de registre, fitxers, syslog i colors de la consola
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Canvia aquestes variables per ajustar quant es registra, on van els fitxers de registre, o per mostrar les marques de temps a la teva pròpia zona horària.

---

## Exemple

Registra més, als fitxers i a la consola, i escriu les marques de temps del registre en hora d'Amsterdam. Al `.env` del projecte compose:

```bash
LOG_LEVEL=info
LOG_TZ=Europe/Amsterdam
```

Des de la 7.14.0 la consola segueix `LOG_LEVEL`, com els fitxers. Fins a la 7.13 tenia un nivell propi, `LOG_CONSOLE_LEVEL`, que ja no es llegeix.

---

## Syslog

Els servidors syslog ja no es configuren aquí: afegeix-los a **Configuració > Connexions > Syslog**, vegeu [Registres](../production/logs.html#syslog). Les variables `LOG_SYSLOG_*` de sota estan obsoletes des de la 7. La primera arrencada que troba `LOG_SYSLOG_HOST` definida les importa una sola vegada com el servidor syslog `syslog`, que rep el registre del servidor, i a partir d'aleshores les ignora.

---

## Variables

Totes les variables d'aquest grup, amb el seu tipus, el seu valor predeterminat i la seva descripció:

{% include env_vars_table.html group="logging" %}
