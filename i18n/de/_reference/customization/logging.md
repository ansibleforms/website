---
layout: default
title: "Protokollierung"
parent: "Umgebungsvariablen"
nav_order: 7
translated_from: dda83db4e85c4ea13b4edf1283284346b821aa0a
---

# Protokollierung
{: .no_toc }

Protokollebenen, Dateien, Syslog und Konsolenfarben
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ändern Sie diese, um festzulegen, wie viel protokolliert wird, wohin die Protokolldateien gehen, oder um Zeitstempel in Ihrer eigenen Zeitzone anzuzeigen.

---

## Beispiel

Mehr protokollieren, in den Dateien und auf der Konsole, und die Zeitstempel des Protokolls in Amsterdamer Zeit schreiben. In der `.env` des Compose-Projekts:

```bash
LOG_LEVEL=info
LOG_TZ=Europe/Amsterdam
```

Ab 7.14.0 folgt die Konsole `LOG_LEVEL`, wie die Dateien. Bis 7.13 hatte sie eine eigene Stufe, `LOG_CONSOLE_LEVEL`, die nicht mehr gelesen wird.

---

## Syslog

Syslog-Server werden nicht mehr hier konfiguriert: Fügen Sie sie unter **Einstellungen > Verbindungen > Syslog** hinzu, siehe [Protokolle](../production/logs.html#syslog). Die Variablen `LOG_SYSLOG_*` unten sind seit 7 veraltet. Der erste Start, der `LOG_SYSLOG_HOST` gesetzt vorfindet, importiert sie einmal als Syslog-Server `syslog`, der das Serverprotokoll empfängt, und ignoriert sie danach.

---

## Variablen

Jede Variable dieser Gruppe, mit Typ, Standardwert und Beschreibung:

{% include env_vars_table.html group="logging" %}
