---
layout: default
title: "Eine Genehmigung beantworten"
parent: "Genehmigungen"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Eine Genehmigung beantworten
{: .no_toc }

Einen Job in der App, in Slack oder aus einer Nachricht in Teams, Telegram oder Ihrer Mail genehmigen oder ablehnen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Für alle, die Jobs genehmigen: wo die Anfragen Sie erreichen, wie Sie antworten und was Ihre Antwort bewirkt.

---

## Die Jobs, die auf Sie warten

Ein Formular kann einen [Genehmigungspunkt](../../forms/approval.html) haben: Sein Job hält dort im Status `approve` an, bis die Personen, die er nennt, geantwortet haben. Sie erfahren es an mehreren Stellen:

- **Die Glocke** in der Kopfzeile zählt die Jobs, die auf eine Genehmigung warten, die Sie erteilen dürfen (siehe [In der App](../../notifications/in-the-app.html)).
- **Jobs > Wartet auf Genehmigung** listet sie auf.
- **Eine Desktop-Benachrichtigung**, wenn Sie sie eingeschaltet haben (siehe [Benachrichtigungen](../notifications.html)).
- **Eine Nachricht** in Slack, Microsoft Teams, Telegram oder Ihrer Mail, wenn das Formular dorthin eine sendet.

---

## Wo Sie antworten können

Ab 7.12.0 enthält auch eine Nachricht **Genehmigen** und **Ablehnen**, sodass Sie dort beginnen können, wo Sie sie lesen:

| Wo | Was Genehmigen und Ablehnen bewirken |
|---|---|
| **Die App** | In der Prüfung des Jobs entscheiden, auf Wunsch mit einem Kommentar |
| **Slack**, über eine Slack-App | In Slack selbst abstimmen, nachdem Slack Sie um Bestätigung bittet |
| **Slack**, über einen Webhook | Die Prüfung des Jobs in AnsibleForms öffnen, wo Sie bestätigen |
| **Microsoft Teams** | Die Prüfung des Jobs in AnsibleForms öffnen, wo Sie bestätigen |
| **Telegram** | Die Prüfung des Jobs in AnsibleForms öffnen, wo Sie bestätigen; es sind Links im Text |
| **Mail** | Die Prüfung des Jobs in AnsibleForms öffnen, wo Sie bestätigen |
| **Eine Desktop-Benachrichtigung**, in Chrome und Edge | Sofort abstimmen, ohne die App zu öffnen |

Wenn Sie nicht angemeldet sind, führt ein Link Sie zuerst durch die Anmeldung und dann zur Prüfung. Ein Link, dessen Genehmigung schon entschieden ist, sagt das und ändert nichts.

Ein Admin wählt beim Hinzufügen des Kanals, wie Slack funktioniert (siehe [In Slack abstimmen](../../notification-channels/slack.html#voting-from-slack)). Um in Slack abzustimmen, braucht Ihr Slack-Konto dieselbe E-Mail-Adresse wie Ihr AnsibleForms-Benutzer. Melden Sie sich über ein Verzeichnis oder Single Sign-on an, müssen Sie sich schon einmal bei AnsibleForms angemeldet haben. Wie jede Nachricht aussieht, steht unter [Genehmigungsanfragen](../../notifications/approvals.html).

---

## Genehmigen oder ablehnen

**Genehmigung prüfen**, auf der Seite des Jobs oder in seinem Zeilenmenü, zeigt, was gefragt wird, das Formular, wer den Job gestartet hat und wann. Es zeigt auch, wie viele Genehmigungen er bisher hat und wann sie abläuft, wenn das Formular das festlegt oder, ab 7.14.0, die Instanz ein [Zeitlimit](../../forms/approval.html#a-time-limit) hat.

| Antwort | Was passiert |
|---|---|
| **Genehmigen** | Der Job läuft weiter oder wartet auf die anderen Genehmiger oder auf seine nächste Stufe |
| **Ablehnen** | Der Job endet als `rejected`, egal, was die anderen Genehmiger entschieden haben. In einem [Workflow](../../workflows/running.html#approvals) schlägt nur die Genehmigung fehl, und der Workflow läuft über ihre Verbindungen *bei Fehler* weiter |

Ab 7.12.0 können Sie einen **Kommentar** hinzufügen, etwa eine Ticketnummer oder den Grund einer Ablehnung. Er wird mit Ihrer Stimme aufbewahrt. Eine Stimme aus Slack oder aus einer Desktop-Benachrichtigung hat keinen Kommentar.

Sie stimmen über eine Genehmigung einmal ab und können Ihre Stimme danach nicht mehr ändern.

---

## Was Sie nicht genehmigen können

Ein Genehmiger kann in zwei Fällen abgewiesen werden, damit mehr als eine Person einen Job ansieht:

- **Ein Job, den Sie selbst gestartet haben**, sofern sein Formular nicht `allowSelf` setzt. Gehören Sie zu seinen Genehmigern, können Sie ihn trotzdem ablehnen, um ihn zurückzuziehen.
- **Eine zweite Stufe desselben Jobs** (ab 7.12.0), wenn Sie eine frühere genehmigt haben, sofern sein Formular nicht `allowSameApprover` setzt.

Beides gilt nicht für einen Admin, der jeden Job genehmigen darf.

---

## Mehrere Genehmiger, Stufen und Fristen

Ab 7.12.0 kann ein Formular mehr als eine Antwort verlangen, oder eine rechtzeitige Antwort:

- **Mehrere Genehmiger**: Der Job wartet, bis genügend verschiedene Personen genehmigt haben, etwa 2 von 3. Eine einzige Ablehnung genügt, um ihn abzulehnen.
- **Stufen**: Eine Gruppe genehmigt nach der anderen, etwa eine Teamleitung, dann die DBAs. Sie werden gefragt, wenn Ihre Stufe beginnt.
- **Eine Frist**: Entscheidet niemand rechtzeitig, wird der Job von selbst abgelehnt oder genehmigt, wie das Formular es sagt.

Während Ihrer Abwesenheit kann jemand anderes für Sie antworten: siehe [Ihre Genehmigungen übertragen](delegating.html). Wie ein Formular das Übrige festlegt, steht unter [Genehmigungspunkte](../../forms/approval.html#approvers-and-stages).

---

## Wer abgestimmt hat

Ab 7.12.0 listet die Seite des Jobs die **Stimmen** auf: wer genehmigt oder abgelehnt hat, wann, für wen, wenn es ein Vertreter war, und mit welchem Kommentar. Bei Stufen zeigt sie jede Stufe und ihren Stand.

Auch die Ausgabe des Jobs sagt es, etwa `approved by maria, 1 of 2`, und `in Slack` bei einer dort abgegebenen Stimme. Telegram, und Slack, wenn es über seine App arbeitet, bearbeiten ihre Nachricht bei jeder Stimme; Teams und ein Slack-Webhook erhalten eine kurze Nachricht, wenn eine Stufe entschieden ist.

Die Stimmen überdauern den Job: Sie bleiben erhalten, wenn er bereinigt wird. Ein Admin oder wer das Audit-Protokoll sehen darf, liest sie alle über die API mit `GET /api/v2/approval-votes`.
