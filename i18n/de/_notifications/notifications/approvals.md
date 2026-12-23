---
layout: default
title: "Genehmigungsanfragen"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Genehmigungsanfragen
{: .no_toc }

Per Mail oder im Chat um Genehmigung bitten und aus der Nachricht entscheiden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wie es funktioniert

Erreicht ein Job einen [Genehmigungspunkt](../forms/approval.html), hält er an und wartet auf eine Entscheidung. AnsibleForms sendet dann eine Genehmigungsanfrage an die Leute, die entscheiden können, per Mail, im Chat oder beides. Sie lesen, was der Job tun will, und antworten aus der Nachricht selbst.

Eine Änderung an einer Produktionsdatenbank, zum Beispiel:

1. Ann startet das Formular; der Job hält an seiner Genehmigung an.
2. Das DBA-Team bekommt eine Mail und eine Nachricht in seinem Teams-Kanal.
3. Maria tippt auf dem Handy auf **Genehmigen**, bestätigt, und der Job läuft.
4. Der Teams-Kanal bekommt eine kurze Notiz: "Job 42: approved by maria at 10:42".

---

## Wer gefragt wird

Die Genehmigung nennt in zwei Listen, wohin ihre Anfrage geht:

- `notifications`: Mailadressen, die die Genehmigungsmail bekommen.
- `channels`: [Benachrichtigungskanäle](../notification-channels.html), die sie als Nachricht bekommen.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Ein paar Details:

- Ein Mailkanal in `channels` sendet die Genehmigungsmail über diesen Server.
- Wer entscheiden darf, kommt aus `roles`, `groups` und `users`, nicht aus diesen Listen.
- Eine Anfrage an jemanden zu senden macht ihn nicht zum Genehmiger.

### Mit Stufen

Hat die Genehmigung [Stufen](../forms/approval.html), fragt jede Stufe, sobald sie beginnt:

- Ihr Titel sagt, welche Stufe es ist: "Production database change: DBAs (stage 2 of 2)".
- Eine Stufe kann eigene `notifications` und `channels` nennen.
- Eine Stufe, die keine nennt, nutzt die der Genehmigung.

So kann die Teamleitung per Mail gefragt werden und die DBAs später in ihrem eigenen Kanal.

---

## Aus der Nachricht entscheiden

Ab 7.12.0 trägt jede Anfrage drei Schaltflächen:

- **Genehmigen**: öffnet die Prüfung des Jobs mit Genehmigen vorausgewählt.
- **Ablehnen**: öffnet die Prüfung des Jobs mit Ablehnen vorausgewählt.
- **Job öffnen**: öffnet die Seite des Jobs.

Wo sie erscheinen:

- **Mail, Microsoft Teams und Slack**: als Schaltflächen.
- **Telegram**: als Links im Text.
- **Webhook**: als {% raw %}`{{approveLink}}`{% endraw %} und {% raw %}`{{rejectLink}}`{% endraw %}, für seinen Payload.

Genehmigen und Ablehnen führen zu AnsibleForms, wo der Genehmiger mit einem Klick bestätigt. Wer nicht angemeldet ist, meldet sich zuerst an, auch per Single Sign-on, und landet im selben Dialog. Mit einer [Slack-App](../notification-channels/slack.html#voting-from-slack) stimmen Genehmiger stattdessen in Slack selbst ab.

### Warum ein Link sicher ist

- Der Link entscheidet allein nichts: der Genehmiger bestätigt noch.
- Die Stimme wird wie jede andere geprüft, also kann nur ein Genehmiger dieser Stufe sie abgeben.
- Ein Mailscanner oder eine Chatvorschau, die den Link öffnet, ändert nichts.
- Ein Link einer beendeten Stufe sagt, dass die Genehmigung schon entschieden ist.

Ein Link sieht so aus: `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Was die Links brauchen

Die Links werden aus der eigenen Adresse der App gebaut, der **Öffentlichen Root-URL** unter **System > Allgemein**, auf dem Tab **Server** (siehe [Hinter einem Reverse Proxy](../production/reverse-proxy.html)). Ohne sie wird keine Genehmigungsmail gesendet, und die Anfragen in Teams, Telegram und Slack enthalten keine Links. Nur eine [Slack-App](../notification-channels/slack.html#voting-from-slack) behält ihr Genehmigen und Ablehnen, die in Slack abstimmen.

---

## Wenn eine Stufe entschieden ist

Ab 7.12.0 erfahren die Kanäle auch, wie jede Stufe endete, sodass niemand eine Anfrage öffnet, die jemand anders schon beantwortet hat.

- **Microsoft Teams und Slack**: eine kurze Folgenachricht, wenn die Stufe endet.
- **Telegram**: Seine Nachricht wird bei jeder Stimme bearbeitet und verliert am Ende ihre Links.
- **Slack-App**: Ihre Nachricht wird bei jeder Stimme bearbeitet und verliert am Ende ihre Schaltflächen.
- **Mail und Webhooks**: nach der Anfrage nichts mehr.

Eine Folgenachricht sagt, wie die Stufe endete und wer entschied:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- ebenso für eine Stufe, die abgelaufen ist, abgebrochen wurde oder deren Job gelöscht wurde.

Sie kommt einmal pro Stufe, egal wie viele abstimmen, sodass eine Stufe mit drei nötigen Genehmigungen den Kanal nicht füllt. Zeiten stehen in der Zeitzone der App (**Einstellungen > Erscheinungsbild > Standardwerte**). Die Stimme einer Vertretung sagt, für wen: "approved by john, for ldap/maria" (siehe [Vertretung](../forms/approval.html)).
