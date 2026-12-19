---
layout: default
title: Slack
parent: Benachrichtigungskanäle
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Eine Nachricht in einem Slack-Kanal, über einen eingehenden Webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Den Webhook anlegen

Slack postet über einen eingehenden Webhook einer Slack-App:

1. Unter [api.slack.com/apps](https://api.slack.com/apps) in Ihrem Workspace **Create New App** (from scratch) wählen.
2. Unter **Incoming Webhooks** **Activate Incoming Webhooks** einschalten.
3. **Add New Webhook to Workspace**, den Kanal wählen und erlauben.
4. Die Webhook-URL kopieren, `https://hooks.slack.com/services/...`.

---

## Der Kanal

Unter **Verbindungen > Benachrichtigungen** mit **Benachrichtigungskanal hinzufügen** den Typ **Slack** wählen. Sein Schritt **Webhook** hat ein Feld:

| Feld | Bedeutung |
|---|---|
| Webhook | Die URL des eingehenden Webhooks. |

Die Adresse ist das Geheimnis, mit dem jeder in den Kanal posten kann: Sie wird verschlüsselt gespeichert und nach dem Speichern nie wieder angezeigt.

In einem Repository oder im Config-Seed ist der Kanal `type: slack` mit `webhook_url: ${SLACK_WEBHOOK}`; siehe [Als Code](../notifications/as-code.html).

---

## Was gepostet wird

Eine Nachricht mit dem Titel fett, dem Text und Schaltflächen:

| Was | Schaltflächen |
|---|---|
| Eine [Job-Benachrichtigung](../notifications/jobs.html) | Eine zum Job |
| Eine [Genehmigungsanfrage](../notifications/approvals.html) | **Genehmigen**, **Ablehnen** und **Job öffnen** (ab 7.12.0) |
| Eine entschiedene Stufe | Eine kurze Folgenachricht, "Job 42: approved by maria at 10:42", mit einer Schaltfläche zum Job (ab 7.12.0) |

**Genehmigen** und **Ablehnen** öffnen den Prüfdialog des Jobs in AnsibleForms mit dieser Wahl; die Stimme ist dort noch ein Klick. Ohne **Öffentliche Root-URL** tragen die Nachrichten keine Schaltflächen.

Eine über einen eingehenden Webhook gepostete Nachricht lässt sich ebenfalls nicht ändern: Was aus einer Genehmigung wurde, kommt als Folgenachricht.

---

## Testen

**Test senden**, auf der Seite des Kanals oder im Zeilenmenü, postet eine Testnachricht in den Kanal: siehe [Einen Kanal testen](testing.html).
