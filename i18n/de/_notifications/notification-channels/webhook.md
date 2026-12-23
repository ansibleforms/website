---
layout: default
title: "Webhook"
parent: "Kanäle"
nav_order: 6
translated_from: f2cd59a946033af4dd8221a4979b930cf45fd83e
---

# Webhook
{: .no_toc }

Eine JSON-Anfrage an einen beliebigen HTTP-Endpunkt, aus einer Vorlage gebaut
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wofür er da ist

Ein Webhook-Kanal sendet eine JSON-Anfrage an eine beliebige Webadresse: ein Ticketsystem, einen Chat, der weder Slack noch Teams ist, oder ein eigenes Skript. Wie das JSON aussieht, bestimmen Sie mit einer Vorlage, sodass die Gegenseite die Felder bekommt, die sie erwartet. Ein nächtliches Patch-Formular kann in Ihrem Service Desk ein Ticket öffnen, wenn sein Lauf fehlschlägt, indem es einen Webhook-Kanal in seinen Benachrichtigungen nennt.

---

## Ihn anlegen

Unter **Verbindungen > Benachrichtigungen**, **Benachrichtigungskanal hinzufügen**, geben Sie ihm einen Namen wie `servicedesk` und wählen den Typ **Webhook**. Drei Schritte folgen:

- **Anmeldedaten**: das **Bearer-Token**, **api**-Anmeldedaten aus [Verbindungen > Anmeldedaten](../credentials.html), deren Passwort als `Authorization: Bearer <password>` gesendet wird. Leer lassen, wenn der Endpunkt kein Token braucht.
- **Endpunkt**: die **Url**, an die die Anfrage geht, die **Methode**, standardmäßig `POST` oder `PUT`, und **TLS-Zertifikat prüfen**, standardmäßig ein. Schalten Sie die Prüfung nur für einen Endpunkt mit selbstsigniertem Zertifikat aus.
- **Payload**: zusätzliche **Header** als JSON-Objekt, etwa `{ "X-Source": "ansibleforms" }`, und der **Payload**, die JSON-Vorlage des Bodys. Lassen Sie den Payload leer, um den unten gezeigten Standard zu senden.

Der Endpunkt hat 10 Sekunden Zeit, mit einem Erfolgsstatus zu antworten; andernfalls sagt das Protokoll, warum es fehlgeschlagen ist, und die Anfrage wird nicht erneut gesendet.

---

## Die Vorlage

{% raw %}
Der Payload ist JSON mit Platzhaltern in doppelten geschweiften Klammern, für jede Nachricht gefüllt:

- `{{title}}` und `{{text}}`: Titel und Text der Benachrichtigung.
- `{{status}}` und `{{event}}`: der Status des Jobs, etwa `failed`, und das Ereignis, etwa `approval`.
- `{{statusMessage}}`: warum der Job [Aufmerksamkeit braucht](../jobs/statuses.html#a-job-that-needs-attention), wenn sein Status `warning` ist; sonst leer (ab 7.8.0).
- `{{jobId}}`, `{{form}}` und `{{user}}`: die ID des Jobs, sein Formular und der Benutzer, der ihn gestartet hat.
- `{{link}}`: der Link zum Job.
- `{{approveLink}}` und `{{rejectLink}}`: bei einer Genehmigungsanfrage die [Links Genehmigen und Ablehnen](../notifications/approvals.html#deciding-from-the-message); sonst leer (ab 7.12.0).

Ein Platzhalter, der ein ganzer JSON-String ist, etwa `"{{text}}"`, wird durch den Wert als JSON ersetzt. Innerhalb eines längeren Strings wird sein Text für JSON maskiert. Ein Platzhalter, den die App nicht kennt, bleibt wie geschrieben. Ein leerer Payload sendet diese Vorlage:

```json
{
  "title": "{{title}}",
  "text": "{{text}}",
  "status": "{{status}}",
  "event": "{{event}}",
  "job": { "id": "{{jobId}}", "form": "{{form}}", "user": "{{user}}" },
  "link": "{{link}}"
}
```
{% endraw %}

---

## Als Code

In einem Repository oder im Config-Seed nennt der Kanal seine Anmeldedaten:

```yaml
controller_notifications:
  - name: servicedesk
    type: webhook
    url: https://servicedesk.example.com/api/tickets
    method: POST
    token_credential: servicedesk-token
```

Siehe [Als Code](../notifications/as-code.html).

---

## Testen

**Test senden**, auf der Seite des Kanals oder in seinem Zeilenmenü, sendet eine Testanfrage an den Endpunkt. Der Test nutzt den Kanal, wie er gespeichert ist, also speichern Sie Ihre Änderungen zuerst, und er funktioniert auch bei einem ausgeschalteten Kanal. Schlägt er fehl, sagt der Dialog warum.
