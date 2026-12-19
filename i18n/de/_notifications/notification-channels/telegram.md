---
layout: default
title: Telegram
parent: Benachrichtigungskanäle
nav_order: 3
translated_from: e5901e558d29fbb2fcd9d548dc4babcfe7c96fdd
---

# Telegram
{: .no_toc }

Eine Nachricht eines Bots in einem Telegram-Chat, einer Gruppe oder einem Kanal
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wofür er da ist

Ein Telegram-Kanal lässt einen Bot von Ihnen in einem Telegram-Chat, einer Gruppe oder einem Kanal posten, etwa in der Bereitschaftsgruppe: einen fehlgeschlagenen nächtlichen Patch-Lauf oder eine Genehmigungsanfrage mit ihren Links. AnsibleForms ruft die Bot API von Telegram auf; Telegram muss AnsibleForms nie erreichen.

---

## Was Sie zuerst brauchen

Einen Bot und die ID des Chats, in den er postet:

1. Schreiben Sie in Telegram an **@BotFather**, senden Sie `/newbot` und beantworten Sie seine Fragen. Er antwortet mit dem Token des Bots, etwa `123456789:AAE...`.
2. Fügen Sie den Bot zu der Gruppe oder dem Kanal hinzu, in die er posten soll. In einem Kanal machen Sie ihn zum Admin, der Nachrichten posten darf.
3. Finden Sie die ID des Chats: senden Sie eine Nachricht in die Gruppe, öffnen Sie dann `https://api.telegram.org/bot<token>/getUpdates` im Browser und lesen Sie `chat.id` in der Antwort. Die ID einer Gruppe oder eines Kanals ist negativ, etwa `-1001234567890`.

In AnsibleForms legen Sie das Token in Anmeldedaten ab: unter [Verbindungen > Anmeldedaten](../credentials.html) erstellen Sie **api**-Anmeldedaten, deren Passwort das Bot-Token ist.

---

## Ihn anlegen

Unter **Verbindungen > Benachrichtigungen**, **Benachrichtigungskanal hinzufügen**, geben Sie ihm einen Namen wie `oncall-telegram` und wählen den Typ **Telegram**. Zwei Schritte folgen:

- **Anmeldedaten**: das **Bot-Token**, die api-Anmeldedaten, die Sie angelegt haben.
- **Bot**: die **Chat-ID**, in die der Bot postet, und die **Bot-API-Adresse**, die Sie leer lassen, außer Sie betreiben einen eigenen Bot-API-Server; leer bedeutet `api.telegram.org`.

---

## Was er postet

Jede Nachricht hat ihren Titel fett, ihren Text und Links darunter:

- Eine [Job-Benachrichtigung](../notifications/jobs.html) hat einen Link zum Job.
- Eine [Genehmigungsanfrage](../notifications/approvals.html) hat ab 7.12.0 **Genehmigen**, **Ablehnen** und **Job öffnen** als Links im Text. Genehmigen und Ablehnen öffnen die Prüfung des Jobs in AnsibleForms mit dieser Wahl; der Genehmiger bestätigt dort. Es sind Links statt Schaltflächen, weil Telegram Schaltflächen zu Adressen ablehnt, die es für ungültig hält, etwa einem Intranet-Namen, und dann die ganze Nachricht verwirft.
- Anders als bei Slack und Teams lässt sich eine Telegram-Nachricht bearbeiten: ab 7.12.0 wird die Genehmigungsanfrage selbst bei jeder Stimme aktualisiert, etwa "Approved by maria at 10:42. 1 of 2 approvals.", und verliert ihre Links Genehmigen und Ablehnen, sobald die Stufe entschieden ist.

Ohne **Öffentliche Root-URL** (**System > Allgemein**, Tab **Server**) tragen die Nachrichten keine Links.

---

## Als Code

In einem Repository oder im Config-Seed nennt der Kanal seine Anmeldedaten:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Siehe [Als Code](../notifications/as-code.html).

---

## Testen

**Test senden**, auf der Seite des Kanals oder in seinem Zeilenmenü, lässt den Bot eine Testnachricht in den Chat posten. Der Test nutzt den Kanal, wie er gespeichert ist, also speichern Sie Ihre Änderungen zuerst, und er funktioniert auch bei einem ausgeschalteten Kanal. Schlägt er fehl, sagt der Dialog warum.
