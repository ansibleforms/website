---
layout: default
title: "Ressourcen"
nav_order: 4
translated_from: ad74fca748b99897dac1115aa617bda76a16b406
---

# Ressourcen
{: .no_toc }

CPU, Arbeitsspeicher und Festplatte, die der Server nutzt
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Die Karten

Der Server misst sich alle 5 Sekunden selbst, und die Seite folgt:

| Karte | Was sie zeigt |
|---|---|
| **CPU** | Wie viel seiner Kerne der Server nutzt, jetzt und in den letzten 10 Minuten |
| **Arbeitsspeicher** | Der belegte Arbeitsspeicher, jetzt und in den letzten 10 Minuten; der Dateicache des Systems zählt nicht |
| **Festplatte** | Wie voll die Festplatte des Datenordners ist, die mit [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), und was frei ist |

Eine Karte trägt ab 85 % den Hinweis **Hoch** und ab 95 % **Sehr hoch**.

---

## Was gemessen wird

In einem Container mit eigenem CPU- oder Speicherlimit wird die Nutzung an diesem Limit gemessen, ohne Limit an der ganzen Maschine. Bei mehreren Controller-Knoten zeigt die Seite den Knoten, der antwortet.
