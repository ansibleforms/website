---
layout: default
title: Benachrichtigungen
nav_order: 1
permalink: /notifications/
translated_from: b22a59a5bace18204c53c26d766d1b09035f1166
---

# Benachrichtigungen
{: .no_toc }

Was AnsibleForms wem wann sagt, und wohin es das sendet
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was gesendet wird

AnsibleForms informiert auf drei Wegen über Jobs: eine Mail oder Kanalnachricht, die ein Formular verlangt, eine Genehmigungsanfrage, und was in der App selbst erscheint.

| Was | Wann | An wen | Festgelegt in |
|---|---|---|---|
| [Job-Benachrichtigungen](notifications/jobs.html) | Ein Job endet oder etwas geschieht mit ihm (gestartet, genehmigt, gelöscht...) | Die `recipients` und `channels` des Formulars | Die `notifications` des Formulars |
| [Genehmigungsanfragen](notifications/approvals.html) | Ein Job wartet auf eine Genehmigung, in jeder Stufe; eine kurze Folgenachricht, sobald die Stufe entschieden ist | Die `notifications` und `channels` der Genehmigung | Die `approval` des Formulars |
| [Die Glocke](notifications/in-the-app.html#the-bell) | Etwas wartet auf Sie: ein pausierter Job, eine Genehmigung, ein Runner, ein fehlgeschlagener Pull | Sie, im Kopfbereich | Nichts: Sie folgt Ihren Rollen |
| [Desktop-Benachrichtigungen](notifications/in-the-app.html#desktop-notifications) | Ein von Ihnen gestarteter Job endet, ein Job wartet auf Ihre Genehmigung | Sie, in diesem Browser | **Profil > Einstellungen** |

---

## Wohin es gesendet wird

Mails und Kanalnachrichten gehen über die [Benachrichtigungskanäle](notification-channels.html), die ein Admin unter **Verbindungen > Benachrichtigungen** anlegt: Mailserver, Microsoft 365, Slack, Microsoft Teams, Telegram und Webhooks. Ein Formular nennt sie über ihren Namen. Sie können auch in einem Repository oder im Config-Seed liegen: siehe [Als Code](notifications/as-code.html).

Eine Benachrichtigung, die nicht gesendet werden kann, wird ins Protokoll geschrieben; sie lässt nie einen Job oder eine Genehmigung fehlschlagen.

---

## In diesem Abschnitt

| Seite | Inhalt |
|---|---|
| [Benachrichtigungskanäle](notification-channels.html) | Die Mailserver und Chat-Kanäle, eine Seite pro Typ |
| [Job-Benachrichtigungen](notifications/jobs.html) | Die `notifications` eines Formulars: wer über seine Jobs informiert wird und wann |
| [Genehmigungsanfragen](notifications/approvals.html) | Um eine Genehmigung bitten, Genehmigen und Ablehnen aus der Nachricht, die Folgenachricht |
| [In der App](notifications/in-the-app.html) | Die Glocke und Desktop-Benachrichtigungen |
| [Als Code](notifications/as-code.html) | Die Kanäle in einem Repository oder im Config-Seed |
