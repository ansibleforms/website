---
layout: default
title: "Kanäle"
nav_order: 5
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a9890260c15489e264d0d5d1b62ca55abd022cc5
---

# Benachrichtigungskanäle
{: .no_toc }

Wohin Mails und Chatnachrichten gehen: Mail, Slack, Teams, Telegram, Webhooks
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Was ein Kanal ist

Ein Benachrichtigungskanal ist ein Ziel, an das AnsibleForms eine Nachricht senden kann: ein Mailserver, ein Slack-Kanal, ein Microsoft-Teams-Kanal, ein Telegram-Chat oder jede Webadresse, die JSON annimmt. Ein Admin legt die Kanäle einmal an, und Formulare nennen sie dann in ihren `notifications` und in ihrer `approval` mit `channels:`. Ein nächtliches Patch-Formular kann `ops-teams` nennen, und ändert sich der Teams-Webhook, ändern Sie ihn an diesem einen Kanal, nicht in jedem Formular.

Eine Nachricht, die nicht gesendet werden kann, wird ins Protokoll geschrieben. Sie lässt nie den Job oder die Genehmigung scheitern, um die es ging.

---

## Die Typen

Jeder Kanal hat einen Typ, der beim Anlegen gewählt wird. Jeder hat hier eine eigene Seite:

- [Mail](notification-channels/mail.html): Mail über einen SMTP-Server, die häufigste Wahl für Genehmigungsanfragen.
- [Microsoft 365](notification-channels/microsoft-365.html): Mail über Microsoft 365 mit einer App-Registrierung statt eines Passworts, ab 7.6.0.
- [Slack](notification-channels/slack.html): eine Nachricht in einem Slack-Kanal, über einen eingehenden Webhook oder, ab 7.12.0, eine Slack-App.
- [Microsoft Teams](notification-channels/teams.html): eine Karte in einem Teams-Kanal, über einen Workflows-Webhook.
- [Telegram](notification-channels/telegram.html): eine Nachricht eines Bots in einem Telegram-Chat.
- [Webhook](notification-channels/webhook.html): eine JSON-Anfrage an einen beliebigen HTTP-Endpunkt, etwa ein Ticketsystem, aus einer Vorlage gebaut.

Ab 7.12.0 trägt eine Genehmigungsanfrage an Slack, Teams, Telegram oder per Mail neben dem Link zum Job auch **Genehmigen** und **Ablehnen**. Siehe [Genehmigungsanfragen](notifications/approvals.html).

---

## Einen Kanal anlegen

Kanäle liegen unter **Verbindungen > Benachrichtigungen**. Die Liste zeigt, ob jeder Kanal aktiviert ist, seinen Namen, seinen Typ und seine Beschreibung; der Standard-Mailserver hat nach seinem Typ eine Plakette **Standard**.

**Benachrichtigungskanal hinzufügen** öffnet einen Dialog in Schritten. Zuerst der **Kanal**: sein Name, den Formulare in `channels:` schreiben, und eine optionale Beschreibung. Dann der **Typ**, der später nicht änderbar ist. Die nächsten Schritte hängen vom Typ ab und sind auf seiner Seite erklärt: Ein Mailkanal fragt nach seinen Anmeldedaten und seinem Absender, ein Slack-Kanal nach seinem Zustellweg, dann nach seinem Webhook oder seiner Slack-App, ein Teams-Kanal nach seinem Webhook, ein Telegram-Kanal nach seinem Bot, ein Webhook nach seinem Endpunkt und seinem Payload.

Danach öffnet eine Zeile die eigene Seite des Kanals, mit den übrigen Schritten als Tabs nach **Details**, und oben rechts **Test senden**, **Löschen** und **Speichern**. Auf **Details** schaltet der Schalter **Aktiviert** den Kanal ein oder aus; ein ausgeschalteter Kanal wird übersprungen, und das Protokoll sagt es. Ein Mailkanal hat dort auch den Schalter **Standard**; er geht nur aus, wenn ein anderer Kanal zum Standard gemacht wird. Beide schreibt **Speichern**. Das Zeilenmenü bietet dieselben Aktionen: **Bearbeiten**, **Aktivieren** oder **Deaktivieren**, **Als Standard festlegen** für Mail, **Test senden** und **Löschen**.

---

## Wer Kanäle ändern darf

Admins und Benutzer mit der Rollenoption `showConnectionsSettings`. Ein solcher Benutzer kann keine Anmeldedaten wählen, die nur ein Admin nennen darf (siehe [Wer Anmeldedaten ändern darf](credentials.html#who-may-change-a-credential)). Ändert er, wohin ein Kanal sendet, etwa die Adresse eines Webhooks oder eine Telegram-Bot-API-Adresse, verliert der Kanal die genannten Anmeldedaten, sofern er nicht in derselben Änderung welche wählt, sodass ein Token nie an ein neues Ziel geht, ohne dass jemand es wählt. Bei einem Mailkanal, der über Microsoft 365 sendet, darf nur ein Admin **Mail-Absender** und **Senden über** ändern.

Ein Kanal aus dem [Config-Seed](seed/) ist auf dieser Seite schreibgeschützt und lässt sich trotzdem testen. Kanäle können auch in einem Repository liegen; siehe [Als Code](notifications/as-code.html).
