---
layout: default
title: "Ressourcen"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Ressourcen
{: .no_toc }

Die CPU, der Arbeitsspeicher, die Anfragen und der Speicherplatz, die der Server nutzt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Ab 7.14.0 sind die Ressourcen vier Seiten, jede mit der jetzigen Nutzung und einem Verlauf von 90 Tagen. In 7.13 waren sie eine Seite, nur mit den letzten 10 Minuten. Der [Zeitraum, das Diagramm und die Tabelle](./#the-period) funktionieren auf allen gleich.

---

## Rechenleistung

Die CPU des Servers, alle 5 Sekunden gemessen. Der Verlauf bewahrt sie stundenweise auf:

| Karte | Was sie zeigt |
|---|---|
| **CPU jetzt** | Wie viel seiner Kerne der Server jetzt nutzt, und der Teil von AnsibleForms selbst. Ihr Tooltip zeigt den Hauptthread, die Last und seit wann AnsibleForms läuft |
| **Mittlere CPU** | Der Durchschnitt des Zeitraums |
| **CPU-Höchstwert** | Die am stärksten ausgelastete Minute des Zeitraums |
| **Zeit über 90 %** | Wie lange die CPU so ausgelastet war |

Der Hauptthread beantwortet jede Anfrage: Ist er nahe 100 %, ist AnsibleForms langsam, egal wie viele Kerne frei sind.

Im Diagramm ist der blaue Teil eines Balkens der Durchschnitt, und der graue Teil reicht bis zum Höchstwert. Die Tabelle hat eine Zeile für jede Stunde oder, bei mehreren Knoten, für jeden Knoten.

---

## Arbeitsspeicher

Der Arbeitsspeicher des Servers, gemessen und aufbewahrt wie die CPU. Der Dateicache des Systems zählt nicht als belegt:

| Karte | Was sie zeigt |
|---|---|
| **Speicher jetzt** | Der belegte Arbeitsspeicher vom gesamten. Ihr Tooltip zeigt den Teil von AnsibleForms, seinen JavaScript-Heap und den Swap |
| **Mittlerer Speicher** | Der Durchschnitt des Zeitraums |
| **Speicher-Höchstwert** | Die Minute des Zeitraums mit dem meisten belegten Arbeitsspeicher |
| **Anteil AnsibleForms** | Der Teil des Arbeitsspeichers des Servers, den AnsibleForms belegt |

Der Heap hat eine eigene Grenze, und AnsibleForms stoppt, wenn er voll ist. Das Diagramm und die Tabelle sind die von **Rechenleistung**.

---

## Netzwerk

Die HTTP-Anfragen, die der Server erhält und stellt. Die Datenbank, LDAP und Mail über SMTP sind kein HTTP, daher zählen sie nicht:

| Karte | Was sie zeigt |
|---|---|
| **Eingehende Anfragen** | Die Anfragen, die AnsibleForms erhält, etwa von einem Browser oder einem Skript, und wie viele es jetzt pro Minute sind |
| **Ausgehende Anfragen** | Die, die AnsibleForms stellt, etwa an einen Runner, einen Secret Store oder einen Benachrichtigungskanal |
| **Fehler** | Eingehende, die der Server mit einem eigenen Fehler beantwortete (500 und höher), und ausgehende, die abgelehnt wurden (400 und höher) oder ohne Antwort blieben |
| **Mittlere Antwortzeit** | Wie lange der Server brauchte, um eine eingehende Anfrage zu beantworten, und die langsamste |

Die Tabelle hat eine Zeile für jede Stunde und jeden Pfad, oder Host bei einer ausgehenden Anfrage, mit ihren Anfragen, den fehlgeschlagenen und der mittleren Dauer. IDs in einem Pfad erscheinen als `:id`, und die Query einer Adresse wird nie aufbewahrt. Die Tabelle enthält die letzten 5000 Zeilen des Zeitraums.

---

## Speicher

Die Festplatte des Datenordners, die mit [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), und die Größe jedes persistenten Ordners:

| Karte | Was sie zeigt |
|---|---|
| **Gesamter Speicherplatz** | Die Größe der Festplatte |
| **Belegter Platz** | Was darauf belegt ist, egal wovon |
| **Freier Platz** | Was übrig ist |
| **Alle Ordner** | Was die persistenten Ordner zusammen belegen |

Das Diagramm zeigt, wie voll die Festplatte an jedem Tag war, und ein Klick auf einen Tag zeigt die Karten und die Ordner dieses Tages. Jede Karte wird mit dem letzten davor gemessenen Tag verglichen.

Die Tabelle hat eine Zeile für jeden Ordner, mit seiner Größe, seinem Anteil an der Festplatte, seinen Dateien und wann sich zuletzt eine geändert hat. Die Ordner werden neu gemessen, wenn Sie die Seite öffnen, höchstens alle 5 Minuten, und mit **Aktualisieren**.

---

## Was gemessen wird

In einem Container mit eigenem CPU- oder Speicherlimit wird die Nutzung an diesem Limit gemessen, ohne Limit an der ganzen Maschine. CPU, Arbeitsspeicher und Festplatte tragen ab 85 % den Hinweis **Hoch** und ab 95 % **Sehr hoch**.

Bei mehreren Controller-Knoten betrifft das, was über den jetzigen Stand gesagt wird, den Knoten, der antwortet. Der Verlauf von **Rechenleistung**, **Arbeitsspeicher** und **Netzwerk** enthält jeden Knoten.
