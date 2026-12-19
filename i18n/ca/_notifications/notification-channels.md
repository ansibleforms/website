---
layout: default
title: Canals de notificació
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /notification-channels/testing.html
permalink: /notification-channels.html
translated_from: 7cfc2749d565772022e6c0d8ecf41493a0513790
---

# Canals de notificació
{: .no_toc }

Envia sol·licituds d'aprovació i notificacions de tasques per correu, a Slack, Microsoft Teams, Telegram o a qualsevol webhook
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: afegeix els servidors de correu i els canals de xat als quals els formularis envien les seves notificacions i aprovacions.

---

## En aquesta secció

| Pàgina | Què hi trobaràs |
|---|---|
| [Correu](notification-channels/mail.html) | Els servidors de correu, el predeterminat i com inicien sessió |
| [Microsoft 365](notification-channels/microsoft-365.html) | Correu a través de Microsoft 365 amb OAuth2, des de la 7.6.0 |
| [Slack](notification-channels/slack.html) | El webhook entrant d'un canal de Slack |
| [Microsoft Teams](notification-channels/teams.html) | El webhook de Workflows d'un canal de Teams |
| [Telegram](notification-channels/telegram.html) | Un bot que publica en un xat de Telegram |
| [Webhook](notification-channels/webhook.html) | Una petició JSON a qualsevol endpoint HTTP |
| [Provar un canal](notification-channels/testing.html) | Envia una prova, i què demostra |


---

## Com funciona

Un **canal de notificació** és un lloc on van les notificacions, que s'afegeix a **Connexions > Notificacions**. Cada canal és d'un d'aquests tipus:

| Tipus | Què envia |
|---|---|
| Correu | Correu a través d'un servidor SMTP o de Microsoft 365: sol·licituds d'aprovació i notificacions de tasques. |
| Slack | Un missatge en un canal de Slack, mitjançant el seu webhook d'entrada, amb un botó que porta a la tasca (i Aprova i Rebutja en una aprovació). |
| Microsoft Teams | Una targeta en un canal de Teams, mitjançant un webhook de Workflows, amb un botó que porta a la tasca (i Aprova i Rebutja en una aprovació). |
| Telegram | Un missatge d'un bot en un xat de Telegram, amb un enllaç a la tasca. |
| Webhook | Una petició JSON a qualsevol endpoint HTTP, construïda a partir d'una plantilla. |

Un formulari nomena els seus canals a les seves [notificacions](notifications/jobs.html) i a la seva [aprovació](notifications/approvals.html), amb `channels:`. Una notificació que no es pot enviar s'escriu al registre; mai no fa fallar la tasca ni l'aprovació.

---

## La pàgina de notificacions

La pàgina de **Connexions > Notificacions** llista tots els canals amb aquestes columnes:

| Columna | Significat |
|---|---|
| Activat | Si se li envien notificacions, vegeu [Notificacions de jobs](notifications/jobs.html#how-the-channels-are-used). |
| Nom | Com el nomenen els formularis a `channels:`. |
| Tipus | Correu, Slack, Microsoft Teams, Telegram o Webhook. El canal de correu predeterminat mostra una etiqueta **Predeterminat** després del seu tipus. |
| Descripció | Per a què serveix el canal. |

**Afegeix un canal de notificació** obre un diàleg: **Canal** (nom i descripció), **Tipus** i després els passos del tipus triat. El tipus es fixa quan es crea el canal i ja no canvia. Una fila obre la pàgina pròpia del canal, amb els mateixos passos com a pestanyes després de **Detalls**, i **Envia una prova**, **Suprimeix** i **Desa** a dalt a la dreta. El menú de la fila ofereix **Edita**, **Activa** o **Desactiva** (segons correspongui), **Fes-lo predeterminat** (correu), **Envia una prova** i **Suprimeix**.

La pestanya **Detalls** de la pàgina d'un canal conté l'interruptor **Activat**, que es desa a l'instant, i per al correu l'interruptor **Predeterminat**, que es desa amb **Desa**.

Un usuari que obre aquestes pàgines amb `showConnectionsSettings` però sense el rol d'admin no pot triar una credencial que només pot nomenar un admin, vegeu [Qui pot canviar una credencial](credentials.html#who-may-change-a-credential). Quan un usuari així canvia on envia un canal (la url d'un webhook o la seva comprovació del certificat, l'adreça de la Bot API de Telegram), el canal perd la credencial que nomenava, tret que en triï una en el mateix canvi.

Un canal declarat a la [llavor de configuració](seed/) és només de lectura en aquesta pàgina, i tot i així es pot provar.

