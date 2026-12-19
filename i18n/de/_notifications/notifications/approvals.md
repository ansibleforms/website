---
layout: default
title: Genehmigungsanfragen
nav_order: 4
translated_from: 31b667454aa68727a0ae909452ee407818919c83
---

# Genehmigungsanfragen
{: .no_toc }

Per Mail oder Kanal um Genehmigung bitten und aus der Nachricht entscheiden
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Wer gefragt wird

Wenn ein Job einen [Genehmigungspunkt](../forms/approval.html) erreicht, wartet er, und die Anfrage der Genehmigung geht hinaus:

- `notifications`: die E-Mail-Adressen, die die Genehmigungsmail erhalten;
- `channels`: die [Benachrichtigungskanäle](../notification-channels.html), die die Genehmigungsnachricht erhalten, Slack, Microsoft Teams, Telegram oder ein Webhook. Ein Mail-Kanal in der Liste sendet die Genehmigungsmail über diesen Server statt über den Standardserver.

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

Mit [Stufen](../forms/approval.html#approvers-and-stages) sendet jede Stufe beim Start ihre eigene Anfrage, mit der Stufe im Titel ("Titel: DBAs (Stufe 2 von 2)"). Eine Stufe kann eigene `notifications` und `channels` nennen; ohne sie gelten die der Genehmigung.

---

## Links Genehmigen und Ablehnen

Ab 7.12.0 hat die Anfrage drei Schaltflächen, **Genehmigen**, **Ablehnen** und **Job öffnen**: auf der Teams-Karte, in der Slack-Nachricht, in der Mail und als Links im Telegram-Text. Ein Webhook erhält die ersten beiden als `{{approveLink}}` und `{{rejectLink}}`.

**Genehmigen** und **Ablehnen** öffnen den Prüfdialog des Jobs mit dieser Wahl ausgefüllt, wenn nötig nach einer Anmeldung (auch Single Sign-on):

```text
https://af.example.com/jobs/42?decide=approve&round=89c33307-...
```

Ein Link entscheidet nichts von selbst: Der Genehmiger klickt die Wahl im Dialog noch an, geprüft wie jede andere Stimme, also ändert ein Mailscanner, der ihn öffnet, nichts. Ein Link einer beendeten Stufe sagt, dass die Genehmigung schon entschieden ist, und wer nicht entscheiden darf, erfährt es. Ohne **Öffentliche Root-URL** (**System > Allgemein**, Tab **Server**, siehe [Reverse Proxy](../production/reverse-proxy.html)) tragen die Nachrichten keine Links.

---

## Sobald eine Stufe entschieden ist

Ab 7.12.0 erfahren die Kanäle, wie sie endete:

| Kanal | Was er erhält |
|---|---|
| Microsoft Teams, Slack | Eine kurze Folgenachricht, wenn die Stufe endet: "Job 42: approved by maria at 10:42", oder abgelehnt, abgelaufen, abgebrochen, gelöscht |
| Telegram | Seine Nachricht wird bei jeder Stimme bearbeitet, mit wer wann gestimmt hat, und verliert ihre Links Genehmigen und Ablehnen, sobald die Stufe endet |
| Mail, Webhook | Nichts weiter |

Die Zeiten sind in der Zeitzone der App (**Einstellungen > Erscheinungsbild > Standardwerte**). Eine Folgenachricht kommt einmal pro Stufe, egal wie viele abstimmen. Die Stimme einer Vertretung sagt, für wen: "approved by john, for ldap/maria" (siehe [Delegation](../forms/approval.html#delegation)).
