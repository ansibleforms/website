---
layout: default
title: Slack
parent: Benachrichtigungskanäle
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: eb85537be19112e648469023c1aa8eb48429dd1e
---

# Slack
{: .no_toc }

Eine Nachricht in einem Slack-Kanal, über einen eingehenden Webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wofür er da ist

Ein Slack-Kanal postet Nachrichten in einen Kanal Ihres Slack-Workspaces, etwa `#ops`: einen fehlgeschlagenen nächtlichen Patch-Lauf oder eine Genehmigungsanfrage, auf die das Team vom Handy aus reagieren kann. AnsibleForms postet über einen eingehenden Webhook, eine geheime Adresse, die Slack Ihnen für diesen Kanal gibt, sodass Slack AnsibleForms nie erreichen muss.

Er postet auf eine von zwei Arten, seine **Zustellung**. Ein **Eingehender Webhook** ist am einfachsten: seine Schaltflächen Genehmigen und Ablehnen öffnen AnsibleForms, wo der Genehmiger bestätigt. Eine **Slack-App** lässt Genehmiger ab 7.12.0 in Slack selbst abstimmen, wie [In Slack abstimmen](#voting-from-slack) erklärt.

---

## Den Webhook in Slack erstellen

Ein eingehender Webhook gehört zu einer Slack-App, die Sie einmal für Ihren Workspace erstellen:

1. Wählen Sie auf [api.slack.com/apps](https://api.slack.com/apps) **Create New App**, dann **From scratch**, und wählen Sie Ihren Workspace.
2. Schalten Sie unter **Incoming Webhooks** **Activate Incoming Webhooks** ein.
3. Wählen Sie **Add New Webhook to Workspace**, wählen Sie den Kanal, etwa `#ops`, und erlauben Sie es.
4. Kopieren Sie die Webhook-URL. Sie beginnt mit `https://hooks.slack.com/services/`.

Jeder Slack-Kanal braucht seinen eigenen Webhook: für `#ops` und `#dba-approvals` legen Sie zwei Webhooks und zwei Kanäle in AnsibleForms an.

---

## Ihn anlegen

Unter **Verbindungen > Benachrichtigungen**, **Benachrichtigungskanal hinzufügen**, geben Sie ihm einen Namen wie `ops-slack` und wählen den Typ **Slack**. Der Schritt **Webhook** fragt nach einer Sache, dem **Webhook**: fügen Sie die kopierte URL ein.

Wer diese Adresse hat, kann in Ihren Kanal posten, daher behandelt AnsibleForms sie als Geheimnis: sie wird verschlüsselt gespeichert und nach dem Speichern nie wieder angezeigt. Um sie zu ändern, fügen Sie eine neue ein.

---

## Was er postet

Jede Nachricht hat ihren Titel fett, ihren Text und Schaltflächen darunter:

- Eine [Job-Benachrichtigung](../notifications/jobs.html) hat eine Schaltfläche zum Job.
- Eine [Genehmigungsanfrage](../notifications/approvals.html) hat ab 7.12.0 **Genehmigen**, **Ablehnen** und **Job öffnen**. Genehmigen und Ablehnen öffnen die Prüfung des Jobs in AnsibleForms mit dieser Wahl; der Genehmiger bestätigt dort, nach der Anmeldung falls nötig.
- Ist eine Genehmigungsstufe entschieden, kommt eine kurze Folgenachricht, etwa "Job 42: approved by maria at 10:42", mit einer Schaltfläche zum Job (ab 7.12.0). Eine über einen Webhook gepostete Nachricht lässt sich danach nicht ändern, daher erfährt der Kanal das Ergebnis über die Folgenachricht.

Ohne **Öffentliche Root-URL** (**System > Allgemein**, Tab **Server**) tragen die Nachrichten keine Schaltflächen, da es keine Adresse gibt, auf die sie zeigen könnten.

---

## Als Code

In einem Repository oder im Config-Seed kommt der Webhook aus einer Umgebungsvariablen, sodass er nie in git steht:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Siehe [Als Code](../notifications/as-code.html).

---

## Testen

**Test senden**, auf der Seite des Kanals oder in seinem Zeilenmenü, postet eine Testnachricht in den Slack-Kanal. Der Test nutzt den Kanal, wie er gespeichert ist, also speichern Sie Ihre Änderungen zuerst, und er funktioniert auch bei einem ausgeschalteten Kanal. Schlägt er fehl, sagt der Dialog warum.

---

## In Slack abstimmen

Ab 7.12.0 kann ein Slack-Kanal über eine Slack-App statt über einen Webhook posten. Seine Genehmigungsanfragen tragen dann die Schaltflächen **Genehmigen** und **Ablehnen**, die in Slack selbst abstimmen, nachdem Slack den Genehmiger um Bestätigung bittet. Die Nachricht wird bei jeder Stimme bearbeitet, etwa "Approved by maria at 10:42 (1 of 2)", und verliert ihre Schaltflächen, sobald die Stufe entschieden ist.

Nichts im Internet muss AnsibleForms erreichen. AnsibleForms öffnet selbst eine Verbindung zu Slack (Slack nennt das Socket Mode), und die Klicks kommen darüber zurück.

### Die Slack-App erstellen

1. Wählen Sie auf [api.slack.com/apps](https://api.slack.com/apps) **Create New App**, dann **From an app manifest**, und wählen Sie Ihren Workspace.
2. Fügen Sie das Manifest unten ein und erstellen Sie die App.
3. Erstellen Sie unter **Basic Information** ein **App-Level Token** mit dem Scope `connections:write`. Es beginnt mit `xapp-`.
4. Installieren Sie sie unter **Install App** in Ihrem Workspace und kopieren Sie das **Bot User OAuth Token**. Es beginnt mit `xoxb-`.
5. Laden Sie den Bot im Slack-Kanal mit `/invite @AnsibleForms` ein und kopieren Sie dann die ID des Kanals unten in seinen Details, etwa `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Erstellen Sie eine Slack-App pro AnsibleForms-Instanz. Slack gibt jeden Klick nur an eine Verbindung einer App, daher würden eine Test- und eine Produktionsinstanz, die sich eine App teilen, beide Klicks verpassen.

### Sie in AnsibleForms hinzufügen

Legen Sie zuerst jedes Token in Anmeldedaten vom Typ **api** unter **Verbindungen > Anmeldedaten** ab, das Token als Passwort: eine für das Bot-Token, eine für das App-Token. Legen Sie dann den Kanal mit dem Typ **Slack** und der Zustellung **Slack-App** an. Er fragt nach der **Kanal-ID**, den Anmeldedaten **Bot-Token** und den Anmeldedaten **App-Token**.

Nach dem Speichern zeigt die Seite des Kanals seine **Verbindung**: verbunden oder warum nicht. **Test senden** prüft beide Tokens und postet eine Testnachricht, sodass ein nicht in den Kanal eingeladener Bot sofort auffällt.

### Wer abstimmt

Wer klickt, ist der AnsibleForms-Benutzer mit derselben Mailadresse wie sein Slack-Konto, unter den Benutzern, die sich schon einmal bei AnsibleForms angemeldet haben. Seine Stimme zählt wie eine in der App abgegebene: die Genehmiger der Genehmigung, Vertretungen, die Zahl der nötigen Genehmigungen und die Regel, dass ein Antragsteller seinen eigenen Job nicht genehmigt, gelten alle. Die Ausgabe des Jobs sagt es, etwa "approved by maria, in Slack".

Kann ein Klick nicht zählen, sieht nur die Person, die geklickt hat, in Slack warum: ihre Mail passt zu keinem Benutzer, sie ist keine Genehmigerin dieser Stufe, oder die Stufe ist schon entschieden.

### Als Code

```yaml
controller_credentials:
  - name: slack-bot
    type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```
