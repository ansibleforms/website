---
layout: default
title: Microsoft Teams
parent: Benachrichtigungskanäle
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

Eine Karte in einem Teams-Kanal, über einen Workflows-Webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wofür er da ist

Ein Microsoft-Teams-Kanal postet Karten in einen Kanal eines Teams, etwa den Kanal Allgemein des Betriebsteams: einen fehlgeschlagenen nächtlichen Patch-Lauf oder eine Genehmigungsanfrage mit Schaltflächen. AnsibleForms postet über einen Workflows-Webhook, eine geheime Adresse, die Teams Ihnen für diesen Kanal gibt, sodass Teams AnsibleForms nie erreichen muss.

---

## Den Webhook in Teams erstellen

Der Webhook ist ein Workflow des Kanals:

1. Öffnen Sie in Teams am Kanal **...** und wählen Sie **Workflows**.
2. Wählen Sie **Post to a channel when a webhook request is received**, geben Sie ihm einen Namen und bestätigen Sie Team und Kanal.
3. Kopieren Sie die URL, die der Workflow nach dem Erstellen zeigt.

Jeder Teams-Kanal braucht seinen eigenen Workflow: für zwei Kanäle legen Sie zwei Workflows und zwei Kanäle in AnsibleForms an.

---

## Ihn anlegen

Unter **Verbindungen > Benachrichtigungen**, **Benachrichtigungskanal hinzufügen**, geben Sie ihm einen Namen wie `ops-teams` und wählen den Typ **Microsoft Teams**. Der Schritt **Webhook** fragt nach einer Sache, dem **Webhook**: fügen Sie die kopierte URL ein.

Wer diese Adresse hat, kann in Ihren Kanal posten, daher behandelt AnsibleForms sie als Geheimnis: sie wird verschlüsselt gespeichert und nach dem Speichern nie wieder angezeigt. Um sie zu ändern, fügen Sie eine neue ein.

---

## Was er postet

Jede Nachricht ist eine Adaptive Card mit ihrem Titel fett, ihrem Text und Schaltflächen darunter:

- Eine [Job-Benachrichtigung](../notifications/jobs.html) hat eine Schaltfläche zum Job.
- Eine [Genehmigungsanfrage](../notifications/approvals.html) hat ab 7.12.0 **Genehmigen**, **Ablehnen** und **Job öffnen**. Genehmigen und Ablehnen öffnen die Prüfung des Jobs in AnsibleForms mit dieser Wahl; der Genehmiger bestätigt dort, nach der Anmeldung falls nötig. Teams kann keine Stimme in der Karte selbst annehmen ohne einen Bot, den Microsoft über eine öffentliche Adresse aufruft, die AnsibleForms nicht braucht.
- Ist eine Genehmigungsstufe entschieden, kommt eine kurze Folgekarte, etwa "Job 42: approved by maria at 10:42", mit einer Schaltfläche zum Job (ab 7.12.0). Eine gepostete Karte lässt sich nicht ändern, daher erfährt der Kanal das Ergebnis über die Folgekarte.

Ohne **Öffentliche Root-URL** (**System > Allgemein**, Tab **Server**) tragen die Karten keine Schaltflächen, da es keine Adresse gibt, auf die sie zeigen könnten.

---

## Als Code

In einem Repository oder im Config-Seed kommt der Webhook aus einer Umgebungsvariablen, sodass er nie in git steht:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Siehe [Als Code](../notifications/as-code.html).

---

## Testen

**Test senden**, auf der Seite des Kanals oder in seinem Zeilenmenü, postet eine Testkarte in den Teams-Kanal. Der Test nutzt den Kanal, wie er gespeichert ist, also speichern Sie Ihre Änderungen zuerst, und er funktioniert auch bei einem ausgeschalteten Kanal. Schlägt er fehl, sagt der Dialog warum.
