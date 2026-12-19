---
layout: default
title: Microsoft Teams
parent: Benachrichtigungskanäle
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Eine Karte in einem Teams-Kanal, über einen Workflows-Webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Den Webhook anlegen

Teams postet über einen Workflows-Webhook des Kanals:

1. In Teams am Kanal **...** > **Workflows** öffnen.
2. **Post to a channel when a webhook request is received** wählen, benennen und Team und Kanal bestätigen.
3. Die URL kopieren, die der Workflow nach dem Anlegen zeigt.

---

## Der Kanal

Unter **Verbindungen > Benachrichtigungen** mit **Benachrichtigungskanal hinzufügen** den Typ **Microsoft Teams** wählen. Sein Schritt **Webhook** hat ein Feld:

| Feld | Bedeutung |
|---|---|
| Webhook | Die URL des Workflows-Webhooks. |

Die Adresse ist das Geheimnis, mit dem jeder in den Kanal posten kann: Sie wird verschlüsselt gespeichert und nach dem Speichern nie wieder angezeigt.

In einem Repository oder im Config-Seed ist der Kanal `type: teams` mit `webhook_url: ${TEAMS_WEBHOOK}`; siehe [Als Code](../notifications/as-code.html).

---

## Was gepostet wird

Eine Adaptive Card mit dem Titel fett, dem Text und Schaltflächen:

| Was | Schaltflächen |
|---|---|
| Eine [Job-Benachrichtigung](../notifications/jobs.html) | Eine zum Job |
| Eine [Genehmigungsanfrage](../notifications/approvals.html) | **Genehmigen**, **Ablehnen** und **Job öffnen** (ab 7.12.0) |
| Eine entschiedene Stufe | Eine kurze Folgenachricht, "Job 42: approved by maria at 10:42", mit einer Schaltfläche zum Job (ab 7.12.0) |

**Genehmigen** und **Ablehnen** öffnen den Prüfdialog des Jobs in AnsibleForms mit dieser Wahl; die Stimme ist dort noch ein Klick. Ohne **Öffentliche Root-URL** tragen die Nachrichten keine Schaltflächen.

Eine gepostete Karte lässt sich nicht mehr ändern: Was aus einer Genehmigung wurde, kommt als Folgenachricht.

---

## Testen

**Test senden**, auf der Seite des Kanals oder im Zeilenmenü, postet eine Testnachricht in den Kanal: siehe [Einen Kanal testen](testing.html).
