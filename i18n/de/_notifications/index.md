---
layout: default
title: "Was gesendet wird"
nav_order: 1
permalink: /notifications/
translated_from: d1b166d8b1dfcd52317b257df2b7c905e52b3bd1
---

# Was gesendet wird
{: .no_toc }

Jede Nachricht, die AnsibleForms sendet, wann und an wen
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Nachrichten über Jobs

Ein Formular kann Leuten mitteilen, wie seine Jobs laufen. Seine Benachrichtigungen senden Neuigkeiten per Mail, Slack, Microsoft Teams, Telegram oder Webhook: wenn ein Job mit einem bestimmten Status endet oder wenn ihm etwas geschieht, etwa sein Start oder seine Genehmigung. Ein fehlgeschlagener nächtlicher Patch-Lauf kann dem Betriebsteam eine Mail schicken und in dessen Teams-Kanal posten, während ein erfolgreicher still bleibt. Siehe [Job-Benachrichtigungen](jobs.html).

---

## Genehmigungsanfragen

Ein Job, der eine Genehmigung braucht, fragt danach. Die `approval` des Formulars nennt die Mailadressen und Kanäle, die gefragt werden, bei mehreren Stufen für jede Stufe, und jede Stufe wird gefragt, sobald sie beginnt. Ab 7.12.0 trägt die Nachricht **Genehmigen** und **Ablehnen**, die die Prüfung des Jobs in AnsibleForms mit dieser Wahl öffnen, sodass ein Genehmiger aus einer Mail oder einem Chat mit zwei Klicks entscheidet; mit einer Slack-App stimmt er direkt in Slack ab. Ist die Stufe entschieden, erhalten Slack und Teams eine kurze Folgenachricht, wer sie wann entschieden hat, und die Nachricht von Telegram oder einer Slack-App wird entsprechend bearbeitet. Siehe [Genehmigungsanfragen](approvals.html).

---

## In der App

Manche Hinweise verlassen AnsibleForms nie. Die Glocke in der Kopfzeile zählt, was auf Sie wartet, etwa einen Job, der auf Ihre Genehmigung wartet, einen pausierten Job oder einen fehlgeschlagenen Pull eines Repositorys; sie folgt Ihren Rollen und braucht keine Einstellung. Desktop-Benachrichtigungen erscheinen in Ihrem Browser, wenn ein von Ihnen gestarteter Job endet oder ein Job auf Ihre Genehmigung wartet; Sie schalten sie unter **Profil > Benachrichtigungen** ein. Siehe [In der App](in-the-app.html).

---

## Wohin gesendet wird

Mails und Chatnachrichten gehen über die [Benachrichtigungskanäle](../notification-channels.html), die ein Admin unter **Verbindungen > Benachrichtigungen** anlegt: Mailserver, Microsoft 365, Slack, Microsoft Teams, Telegram und Webhooks. Ein Formular nennt einen Kanal bei seinem Namen, sodass sich der Webhook oder das Passwort eines Kanals an einer Stelle ändert. Kanäle können auch in einem Repository oder im Config-Seed liegen, beschrieben unter [Als Code](as-code.html).

Eine Nachricht, die nicht gesendet werden kann, wird ins Protokoll geschrieben. Sie lässt nie einen Job oder eine Genehmigung scheitern. Die Mails zu Jobs und Genehmigungen brauchen die **Öffentliche Root-URL** (**System > Allgemein**, Tab **Server**): Solange sie leer ist, wird keine gesendet.
