---
layout: default
title: "Zusammenfassung"
nav_order: 2
translated_from: cf57ed44d8b43264c2ae84fe82597df53a21ef73
---

# Zusammenfassung
{: .no_toc }

Was gerade läuft, wie der heutige Tag verlief und was Aufmerksamkeit braucht
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was Aufmerksamkeit braucht

Diese Zeilen stehen oben auf der Seite, nur solange es etwas anzusehen gibt. Ein Klick auf eine öffnet ihre Seite:

| Zeile | Erscheint, wenn |
|---|---|
| **Heute beendete Jobs, die Aufmerksamkeit erfordern** | Ein Job von heute endete mit einer Warnung |
| **Runner, die auf Genehmigung warten** | Ein Runner oder ein Builder um Aufnahme bat |
| **Nicht verbunden** | Ein eingeschalteter Runner oder Builder nicht verbunden ist |
| **Repository mit fehlgeschlagenem Pull** | Der letzte Pull eines Repositorys fehlschlug |
| **Repository mit fehlgeschlagenem Push** | Der letzte Push eines Repositorys fehlschlug |
| **Festplatte fast voll** | Die Festplatte des Datenordners zu 85 % oder mehr belegt ist |
| **Prüfungen mit Warnung** | Eine Prüfung der Seite [Status](status.html) gelb ist; eine rote bekommt eine eigene Zeile |

---

## Die Jobs von heute

Jede Gruppe unten hat eine Karte mit ihrer Anzahl, und ein Klick auf die Karte öffnet ihre Tabelle:

* **Für heute geplante Jobs**
* **Laufende Jobs**
* **Pausierte Jobs**
* **Zu genehmigende Jobs**
* **Erfolgreiche Jobs heute**
* **Fehlerhafte Jobs heute**

Heute beginnt um Mitternacht in der Zeitzone Ihres Browsers. Die Seite zeigt die Jobs, die Sie unter **Jobs** sehen dürfen, und die geplanten nur, wenn Sie die Zeitpläne sehen dürfen. Sie aktualisiert sich alle 30 Sekunden und sofort, wenn sich ein Job, ein Runner oder ein Repository ändert. Die Prüfungen der Seite **Status** fragen andere Systeme ab, daher laufen sie seltener: beim Öffnen der Seite, danach alle 5 Minuten und mit **Aktualisieren**.
