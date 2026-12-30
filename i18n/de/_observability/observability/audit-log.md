---
layout: default
title: "Audit-Protokoll"
nav_order: 9
translated_from: bdb04ff06dd60805a4f67120f2e20acd570a69e1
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

Jeder Eintrag hat seine Uhrzeit, den Akteur (ein Benutzer oder die Anwendung selbst für ihre eigenen Aufgaben), die Client-IP-Adresse, die Aktion, ihr Ziel und ihr Ergebnis: `success`, `failure` oder `denied`. Der Pfeil einer Zeile zeigt ihr Ziel und ihre Details, wie sie gespeichert sind. Einträge lassen sich auf der Seite weder ändern noch löschen. Benutzer mit der Rollenoption `showSettings` oder `showAuditLog` können sie öffnen.

Die IP-Adresse ist die, die AnsibleForms sieht, also die des Proxys, wenn es hinter einem läuft. Setzen Sie [`TRUST_PROXY`](../customization/server.html#env_TRUST_PROXY) auf die Anzahl oder die Adressen Ihrer Proxys, dann erfasst AnsibleForms stattdessen die Client-Adresse, die der Proxy in `X-Forwarded-For` meldet; siehe [Reverse Proxy](../production/reverse-proxy.html).

---

## Die Einträge lesen

Ab 7.14.0 zeigt die Seite die Einträge des neben dem Titel gewählten [Zeitraums](./#the-period), beim Öffnen heute. Ihre Karten vergleichen den Zeitraum mit dem davor:

| Karte | Was sie zeigt |
|---|---|
| **Einträge** | Die Einträge des Zeitraums |
| **Benutzer** | Von wie vielen verschiedenen Benutzern sie stammen |
| **Fehlgeschlagen** | Die Aktionen, die fehlgeschlagen sind |
| **Verweigert** | Die Aktionen, die verweigert wurden |

Das Diagramm zeigt die Einträge nach Ergebnis, und ein Klick auf einen Tag zeigt nur diesen Tag. Die Tage und die Uhrzeiten sind in der Zeitzone Ihrer [Einstellungen](../profile/preferences.html).

Die Suche findet die Einträge, die jedes ihrer Wörter in einer der Spalten haben. Ein Klick auf die Kopfzeile einer Spalte sortiert danach oder filtert: **Zeit** nach einem ersten und einem letzten Tag, die dann den Zeitraum ersetzen, und **Benutzer**, **Aktion** und **Ergebnis** nach einem Wert.

**Spalten** blendet Spalten aus, und **CSV exportieren** speichert jeden Eintrag, den die Suche und die Filter übrig lassen, nicht nur die angezeigte Seite. Bis 7.13 standen die Filter über der Tabelle, mit einem Jahr, einem Monat und einem Tag statt des Zeitraums, und die Schaltfläche hieß **Herunterladen**.

Ein Skript bekommt dieselbe Datei von `/api/v2/audit/download` und die Zahlen der Karten und des Diagramms, ab 7.14.0, von `/api/v2/audit/summary`.

---

## Außerhalb der Instanz aufbewahren

Um den Audit-Trail außerhalb der Instanz aufzubewahren, für ein SIEM, fügen Sie einen Syslog-Server hinzu, der die Audit-Einträge empfängt (siehe [Syslog](../production/logs.html#syslog)). Jeder Eintrag wird sofort gesendet, als eine Zeile `audit {...}` mit dem Eintrag als JSON, unabhängig von der Stufe des Servers. Die Syslog-Kopie wird weder von der [Aufbewahrung](../production/logs.html#retention) entfernt noch durch eine Wiederherstellung der Datenbank ersetzt.
