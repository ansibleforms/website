---
layout: default
title: "Genehmigungen"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Genehmigungen
{: .no_toc }

Die Jobs genehmigen oder ablehnen, die auf Sie warten, und Ihre Genehmigungen in Ihrer Abwesenheit übertragen
{: .fs-6 .fw-300 }

---

Für alle, die Jobs genehmigen: was auf Sie wartet und wer antwortet, während Sie abwesend sind.

---

## Wie Genehmigungen funktionieren

Ein Formular kann eine Genehmigung verlangen, bevor es läuft, oder zwischen zwei seiner Schritte. Sein Job wartet dann, bis die im Formular genannten Personen geantwortet haben, und läuft je nach Antwort weiter oder endet.

Sie können in der App antworten oder von einer Nachricht aus beginnen: Ab 7.12.0 hat eine Anfrage in Slack, Microsoft Teams, Telegram oder Ihrer Mail **Genehmigen** und **Ablehnen**. Mit einer [Slack-App](../notification-channels/slack.html#voting-from-slack) stimmen Sie in Slack selbst ab; die anderen öffnen den Job in AnsibleForms, wo Sie bestätigen (siehe [Wo Sie antworten können](approvals/answering.html#where-you-can-answer)).

Während Ihrer Abwesenheit kann dank einer Vertretung jemand anderes für Sie antworten. Wie ein Formular eine Genehmigung verlangt, steht unter [Genehmigungspunkte](../forms/approval.html), für alle, die Formulare bauen.

---

## Was eine Genehmigung kann

Release 7.12.0 hat all das gebracht. Das Formular legt die Genehmiger, die Stufen und die Frist fest; der Rest steht bei jeder Genehmigung bereit:

| Was | Was es für Sie bedeutet | Mehr lesen |
|---|---|---|
| **Mehrere Genehmiger (Quorum)** | Der Job wartet, bis genügend verschiedene Personen genehmigt haben, etwa 2 von 3 | [Mehrere Genehmiger](../forms/approval.html#several-approvers) |
| **Stufen** | Eine Gruppe genehmigt nach der anderen, jede Stufe mit eigenen Genehmigern und eigenem Quorum | [Genehmiger und Stufen](../forms/approval.html#approvers-and-stages) |
| **Gruppen und Benutzer** | Genehmiger werden außer über eine Rolle auch über eine Gruppe oder als Benutzer genannt | [Genehmiger und Stufen](../forms/approval.html#approvers-and-stages) |
| **Frist** | Entscheidet niemand rechtzeitig, wird der Job von selbst abgelehnt oder genehmigt | [Eine Frist](../forms/approval.html#a-time-limit) |
| **Vertretung** | Ein Benutzer, eine Gruppe oder eine Rolle antwortet für Sie, während Sie abwesend sind | [Ihre Genehmigungen übertragen](approvals/delegating.html) |
| **Aus einer Nachricht antworten** | Slack, Teams, Telegram und Mail enthalten **Genehmigen** und **Ablehnen** | [Wo Sie antworten können](approvals/answering.html#where-you-can-answer) |
| **Kommentare und Stimmen** | Sie sagen, warum, und der Job zeigt, wer wann und für wen abgestimmt hat | [Wer abgestimmt hat](approvals/answering.html#who-voted) |

Zwei Regeln sorgen dafür, dass eine zweite Person hinsieht: Ab 7.3.0 genehmigen Sie keinen Job, den Sie gestartet haben, und ab 7.12.0 genehmigen Sie nicht zwei Stufen desselben Jobs. Ein Formular kann jede der beiden aufheben.

---

## In diesem Abschnitt

Jedes Thema hat eine eigene Seite:

| Seite | Inhalt |
|---|---|
| [Eine Genehmigung beantworten](approvals/answering.html) | Einen Job in der App, in Slack oder aus einer Nachricht in Teams, Telegram oder Ihrer Mail genehmigen oder ablehnen |
| [Ihre Genehmigungen übertragen](approvals/delegating.html) | Jemand anderen für Sie genehmigen lassen, während Sie abwesend sind |
| [Vertretungen verwalten](approvals/managing.html) | Wer übertragen darf und die Vertretungen aller Benutzer |
