---
layout: default
title: "Erneut starten und Audit"
parent: "Chat-Assistent"
nav_order: 4
translated_from: fb24fe9417e868ce469a94f6e1fdf322c340b4b7
---

# Erneut starten und Audit
{: .no_toc }

Erneut starten aus dem Chat, der Audit-Trail und die Einschränkungen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Erneut starten

Eine Anfrage wie „Starte Job 1234 erneut“ (der Benutzer muss die Job-ID eintippen, sofern der Chat den Job nicht selbst gestartet hat), für einen Job eines teilnehmenden Formulars, zeigt eine Vorschau des erneuten Starts nach denselben Regeln wie `relaunch_job` des MCP-Servers, einschließlich der Passwortregel der [Start-Validierung](../launch-validation), und zeigt eine Zusammenfassung **Erneut starten**; die Schaltfläche startet ihn einmal. „Starte Job 1234 erneut mit Server web02“ ändert nur dieses Feld.

---

## Audit

Jeder Start aus dem Chat wird als **chat.launch** aufgezeichnet, mit dem Benutzer, dem Job, dem Formular, dem Anbieter, dem Payload-Hash der genehmigten Zusammenfassung und, bei einem erneuten Start, dem Job, den er erneut ausführt. Änderungen an den Chat-Einstellungen werden wie jede andere Änderung der Einstellungen aufgezeichnet.

---

## Einschränkungen

Der Chat-Assistent kann noch nicht alles, was ein Browser kann:

- Passwörter und Datei-Uploads werden nicht ausgefüllt: Ein Formular, das so etwas braucht, wird aus dem Browser gestartet.
- **Wizard-Formulare** nehmen erst ab 7.4.1 teil. Ein optionaler Schritt, zu dem der Benutzer keine Antwort gibt, wird übersprungen, und der Assistent sagt es.
- Antworten kommen in einem Stück; Streaming wird noch nicht unterstützt.
- Das Modell kann eine Anfrage missverstehen. Die Zusammenfassungskarte zeigt genau, was gesendet wird; prüfen Sie sie, bevor Sie auf **Starten** klicken.
