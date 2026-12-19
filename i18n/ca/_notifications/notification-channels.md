---
layout: default
title: Canals de notificació
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: a2689812e9677646aa2dec72f0703fc2077f2048
---

# Canals de notificació
{: .no_toc }

On van correus i missatges: correu, Slack, Teams, Telegram, webhooks
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què és un canal

Un canal de notificació és un lloc on AnsibleForms pot enviar un missatge: un servidor de correu, un canal de Slack, un canal de Microsoft Teams, un xat de Telegram o qualsevol adreça web que accepti JSON. Un admin afegeix els canals una vegada, i després els formularis els anomenen a les seves `notifications` i a la seva `approval` amb `channels:`. Un formulari de pegats nocturns pot anomenar `ops-teams`, i quan canvia el webhook de Teams, el canvies en aquest únic canal, no a cada formulari.

Un missatge que no es pot enviar s'escriu al registre. Mai fa fallar el job ni l'aprovació de què tractava.

---

## Els tipus

Cada canal té un tipus, triat quan el crees. Cada tipus té aquí la seva pròpia pàgina:

- [Correu](notification-channels/mail.html): correu per un servidor SMTP, l'opció més habitual per a les sol·licituds d'aprovació.
- [Microsoft 365](notification-channels/microsoft-365.html): correu per Microsoft 365 amb un registre d'aplicació en lloc d'una contrasenya, des de la 7.6.0.
- [Slack](notification-channels/slack.html): un missatge en un canal de Slack, mitjançant un webhook d'entrada.
- [Microsoft Teams](notification-channels/teams.html): una targeta en un canal de Teams, mitjançant un webhook de Workflows.
- [Telegram](notification-channels/telegram.html): un missatge d'un bot en un xat de Telegram.
- [Webhook](notification-channels/webhook.html): una petició JSON a qualsevol endpoint HTTP, com ara una eina de tiquets, construïda a partir d'una plantilla.

Des de la 7.12.0, una sol·licitud d'aprovació enviada a Slack, Teams, Telegram o per correu porta **Aprova** i **Rebutja** a més de l'enllaç al job. Vegeu [Sol·licituds d'aprovació](notifications/approvals.html).

---

## Afegir un canal

Els canals són a **Connexions > Notificacions**. La llista mostra el nom de cada canal, el seu tipus i la seva descripció; el servidor de correu predeterminat té una etiqueta **Predeterminat** després del seu tipus.

**Afegeix un canal de notificació** obre un diàleg per passos. Primer el **Canal**: el seu nom, que és el que els formularis escriuen a `channels:`, i una descripció opcional. Després el **Tipus**, que no es pot canviar més endavant. Els passos següents depenen del tipus i s'expliquen a la seva pàgina: un canal de correu demana la seva credencial i el seu remitent, un canal de Slack o de Teams el seu webhook, un canal de Telegram el seu bot, i un webhook el seu endpoint i el seu contingut.

Un cop creat, una fila obre la pàgina pròpia del canal, amb els mateixos passos com a pestanyes després de **Detalls**, i **Envia una prova**, **Suprimeix** i **Desa** a dalt a la dreta. A **Detalls**, l'interruptor **Activat** activa o desactiva el canal; un canal desactivat s'omet i el registre ho diu. Un canal de correu també hi té l'interruptor **Predeterminat**. Tots dos es desen amb **Desa**. El menú de la fila ofereix les mateixes accions: **Edita**, **Activa** o **Desactiva**, **Fes-lo predeterminat** per al correu, **Envia una prova** i **Suprimeix**.

---

## Qui pot canviar els canals

Els admins, i els usuaris amb l'opció de rol `showConnectionsSettings`. Un usuari així no pot triar una credencial que només pot anomenar un admin (vegeu [Qui pot canviar una credencial](credentials.html#who-may-change-a-credential)). Quan canvia on envia un canal, com ara l'adreça d'un webhook o l'adreça de la Bot API de Telegram, el canal perd la credencial que anomenava tret que en triï una en el mateix canvi, així que un token mai s'envia a un lloc nou sense que algú ho triï.

Un canal declarat al [config seed](seed/) és de només lectura en aquesta pàgina, i tot i així es pot provar. Els canals també es poden guardar en un repositori; vegeu [Com a codi](notifications/as-code.html).
