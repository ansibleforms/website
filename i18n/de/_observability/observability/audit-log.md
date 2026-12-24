---
layout: default
title: "Audit-Protokoll"
nav_order: 6
translated_from: b00f507feacd3aa363df714ea9be54676df1aa29
---

# Audit-Protokoll
{: .no_toc }

Wer was geändert hat und ob es erlaubt war
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Audit-Trail

Die Seite **Audit-Protokoll** (unter **Observability > Protokolle**) hält fest, wer was geändert hat, was die Protokolldateien nicht gut beantworten. Sie erfasst:

* jede über die API vorgenommene Änderung (`POST`, `PUT`, `PATCH`, `DELETE`), einschließlich mit 401 oder 403 abgewiesener Versuche
* Anmeldungen, mit dem versuchten Benutzernamen
* Ereignisse der Anwendung selbst, etwa nächtliche Backups, entfernte Backups, bereinigte Jobs und Anwendungen des Config-Seeds

Jeder Eintrag hat seine Uhrzeit, den Akteur (ein Benutzer oder die Anwendung selbst für ihre eigenen Aufgaben), die Client-IP-Adresse, die Aktion, ihr Ziel und ihr Ergebnis: `success`, `failure` oder `denied`. Die Seite filtert nach Akteur, Aktion, Ergebnis und, ab 7.7.0, nach Jahr, Monat oder Tag, und **Herunterladen** speichert die Einträge als CSV-Datei. Benutzer mit der Rollenoption `showSettings` oder `showAuditLog` können sie öffnen.

Die IP-Adresse ist die, die AnsibleForms sieht, also die des Proxys, wenn es hinter einem läuft. Setzen Sie [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) auf die Anzahl oder die Adressen Ihrer Proxys, dann erfasst AnsibleForms stattdessen die Client-Adresse, die der Proxy in `X-Forwarded-For` meldet; siehe [Reverse Proxy](../production/reverse-proxy.html).

---

## Außerhalb der Instanz aufbewahren

Um den Audit-Trail außerhalb der Instanz aufzubewahren, für ein SIEM, fügen Sie einen Syslog-Server hinzu, der die Audit-Einträge empfängt (siehe [Syslog](../production/logs.html#syslog)). Jeder Eintrag wird sofort gesendet, als eine Zeile `audit {...}` mit dem Eintrag als JSON, unabhängig von der Stufe des Servers. Die Syslog-Kopie wird weder von der [Aufbewahrung](../production/logs.html#retention) entfernt noch durch eine Wiederherstellung der Datenbank ersetzt.
