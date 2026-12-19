---
layout: default
title: Telegram
parent: Canals de notificació
nav_order: 3
translated_from: e5901e558d29fbb2fcd9d548dc4babcfe7c96fdd
---

# Telegram
{: .no_toc }

Un missatge d'un bot en un xat, un grup o un canal de Telegram
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per a què serveix

Un canal de Telegram fa que un bot teu publiqui en un xat, un grup o un canal de Telegram, per exemple el grup de guàrdia: una execució nocturna de pegats que falla, o una sol·licitud d'aprovació amb els seus enllaços. AnsibleForms crida la Bot API de Telegram; Telegram mai no necessita arribar a AnsibleForms.

---

## Què necessites abans

Un bot i l'id del xat on publica:

1. A Telegram, parla amb **@BotFather**, envia `/newbot` i respon les seves preguntes. Et respon amb el token del bot, com ara `123456789:AAE...`.
2. Afegeix el bot al grup o al canal on ha de publicar. En un canal, fes-lo admin amb permís per publicar missatges.
3. Troba l'id del xat: envia un missatge al grup, obre `https://api.telegram.org/bot<token>/getUpdates` en un navegador i llegeix `chat.id` a la resposta. L'id d'un grup o d'un canal és un nombre negatiu, com ara `-1001234567890`.

A AnsibleForms, guarda el token en una credencial: a [Connexions > Credencials](../credentials.html), crea una credencial **api** la contrasenya de la qual sigui el token del bot.

---

## Afegir-lo

A **Connexions > Notificacions**, **Afegeix un canal de notificació**, posa-li un nom com ara `oncall-telegram` i tria el tipus **Telegram**. Segueixen dos passos:

- **Credencials**: el **Token del bot**, la credencial api que has creat.
- **Bot**: l'**Id del xat** on publica el bot, i l'**Adreça de la Bot API**, que deixes buida tret que tinguis un servidor Bot API propi; buida vol dir `api.telegram.org`.

---

## Què publica

Cada missatge té el títol en negreta, el text i enllaços a sota:

- Una [notificació de job](../notifications/jobs.html) té un enllaç al job.
- Una [sol·licitud d'aprovació](../notifications/approvals.html) té, des de la 7.12.0, **Aprova**, **Rebutja** i **Obre la tasca** com a enllaços al text. Aprova i Rebutja obren la revisió del job a AnsibleForms amb aquesta opció preparada; l'aprovador encara ho confirma allà. Són enllaços i no botons perquè Telegram rebutja els botons cap a adreces que considera no vàlides, com ara un nom d'intranet, i descartaria tot el missatge.
- A diferència de Slack i Teams, un missatge de Telegram es pot editar: des de la 7.12.0 la mateixa sol·licitud d'aprovació s'actualitza a cada vot, com ara "Approved by maria at 10:42. 1 of 2 approvals.", i perd els enllaços Aprova i Rebutja un cop decidida l'etapa.

Sense **URL arrel pública** (**Sistema > General**, pestanya **Servidor**) els missatges no porten enllaços.

---

## Com a codi

En un repositori o al config seed, el canal anomena la seva credencial:

```yaml
controller_notifications:
  - name: oncall-telegram
    type: telegram
    token_credential: telegram-bot
    chat_id: "-1001234567890"
```

Vegeu [Com a codi](../notifications/as-code.html).

---

## Provar

**Envia una prova**, a la pàgina del canal o al menú de la fila, fa que el bot publiqui un missatge de prova al xat. La prova fa servir el canal tal com està desat, així que desa primer els canvis, i funciona en un canal desactivat. Si falla, el diàleg diu per què.
