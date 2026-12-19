---
layout: default
title: Slack
parent: Canals de notificació
nav_order: 2
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 41aa8bc5d95db8de29026e874fa6765770713ee5
---

# Slack
{: .no_toc }

Un missatge en un canal de Slack, mitjançant un webhook entrant
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Crear el webhook

Slack publica mitjançant un webhook entrant d'una app de Slack:

1. A [api.slack.com/apps](https://api.slack.com/apps), **Create New App** (from scratch) al vostre espai de treball.
2. A **Incoming Webhooks**, activeu **Activate Incoming Webhooks**.
3. **Add New Webhook to Workspace**, trieu el canal i autoritzeu-lo.
4. Copieu la URL del webhook, `https://hooks.slack.com/services/...`.

---

## El canal

A **Connexions > Notificacions**, **Afegeix un canal de notificació** amb el tipus **Slack**. El seu pas **Webhook** té un camp:

| Camp | Significat |
|---|---|
| Webhook | La URL del webhook entrant. |

L'adreça és el secret que permet a qualsevol publicar al canal: es desa xifrada i no es torna a mostrar un cop desada.

En un repositori o al config seed, el canal és `type: slack` amb `webhook_url: ${SLACK_WEBHOOK}`; vegeu [Com a codi](../notifications/as-code.html).

---

## Què publica

Un missatge amb el títol en negreta, el text i botons:

| Què | Botons |
|---|---|
| Una [notificació de job](../notifications/jobs.html) | Un cap al job |
| Una [sol·licitud d'aprovació](../notifications/approvals.html) | **Aprova**, **Rebutja** i **Obre el job** (des de 7.12.0) |
| Una etapa decidida | Un breu seguiment, "Job 42: approved by maria at 10:42", amb un botó cap al job (des de 7.12.0) |

**Aprova** i **Rebutja** obren el diàleg de revisió del job a AnsibleForms amb aquesta opció; el vot encara és un clic allà. Sense **URL arrel pública** els missatges no porten botons.

Un missatge publicat mitjançant un webhook entrant tampoc no es pot canviar: el que ha passat amb una aprovació arriba com a seguiment.

---

## Provar

**Envia una prova**, a la pàgina del canal o al menú de la fila, publica un missatge de prova al canal: vegeu [Provar un canal](testing.html).
