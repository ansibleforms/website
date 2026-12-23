---
layout: default
title: "Wann er entfernt wird"
parent: "Gespeicherte Jobs"
nav_order: 4
translated_from: b5850a37b7666bc90b83b16ed26629af6a56fff7
---

# Wann er entfernt wird
{: .no_toc }

An einem Datum, nach Tagen ohne Verwendung oder nie
{: .fs-6 .fw-300 }

---

Für Benutzer, die Jobs speichern, und für den Admin, der eine Grenze für alle festlegt.

Jeder gespeicherte Job gibt an, wann er entfernt wird: nie, an einem Datum oder sobald er einige Tage unbenutzt war.

| Auswahl | Was sie bewirkt |
|---|---|
| **Nie** | Behält ihn, bis jemand ihn löscht. Nicht angeboten, solange `STORED_JOB_UNUSED_DAYS` gesetzt ist |
| **An einem Datum** | Entfernt ihn an diesem Datum |
| **Wenn unbenutzt seit N Tagen** | Entfernt ihn, sobald so viele Tage lang kein Job aus ihm gestartet wurde |

Ein Admin kann [`STORED_JOB_UNUSED_DAYS`](../../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) setzen (**Einstellungen > System > Allgemein**, Tab **Aufbewahrung**). Dann wird jeder gespeicherte Job entfernt, der so viele Tage unbenutzt blieb; die eigenen Tage eines gespeicherten Jobs können nur weniger sein, der Speichern-Dialog beginnt mit ihnen, und einer mit Datum wird trotzdem entfernt, sobald er so lange unbenutzt ist. Die Tage zählen ab der letzten Verwendung oder, bei einem nie verwendeten gespeicherten Job, ab dem Speichern. Der Standardwert 0 entfernt nie einen, weil er unbenutzt ist.

Die [Systemaufgabe](../system-tasks.html) **Gespeicherte Jobs bereinigen** entfernt sie, standardmäßig jeden Tag um 04:00 (in `LOG_TZ`), je nachdem, was zuerst eintritt: ihr Datum oder ihre Tage.
