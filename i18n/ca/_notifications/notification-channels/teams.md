---
layout: default
title: Microsoft Teams
parent: Canals de notificació
nav_order: 2.5
translated_from: 0f83cd0fc204c88de9b0a7708e9d1100ff8966c2
---

# Microsoft Teams
{: .no_toc }

Una targeta en un canal de Teams, mitjançant un webhook de Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Crear el webhook

Teams publica mitjançant un webhook de Workflows del canal:

1. A Teams, al canal, obriu **...** > **Workflows**.
2. Trieu **Post to a channel when a webhook request is received**, poseu-li nom i confirmeu l'equip i el canal.
3. Copieu la URL que mostra el workflow un cop creat.

---

## El canal

A **Connexions > Notificacions**, **Afegeix un canal de notificació** amb el tipus **Microsoft Teams**. El seu pas **Webhook** té un camp:

| Camp | Significat |
|---|---|
| Webhook | La URL del webhook de Workflows. |

L'adreça és el secret que permet a qualsevol publicar al canal: es desa xifrada i no es torna a mostrar un cop desada.

En un repositori o al config seed, el canal és `type: teams` amb `webhook_url: ${TEAMS_WEBHOOK}`; vegeu [Com a codi](../notifications/as-code.html).

---

## Què publica

Una Adaptive Card amb el títol en negreta, el text i botons:

| Què | Botons |
|---|---|
| Una [notificació de job](../notifications/jobs.html) | Un cap al job |
| Una [sol·licitud d'aprovació](../notifications/approvals.html) | **Aprova**, **Rebutja** i **Obre el job** (des de 7.12.0) |
| Una etapa decidida | Un breu seguiment, "Job 42: approved by maria at 10:42", amb un botó cap al job (des de 7.12.0) |

**Aprova** i **Rebutja** obren el diàleg de revisió del job a AnsibleForms amb aquesta opció; el vot encara és un clic allà. Sense **URL arrel pública** els missatges no porten botons.

Una targeta publicada ja no es pot canviar: el que ha passat amb una aprovació arriba com a seguiment.

---

## Provar

**Envia una prova**, a la pàgina del canal o al menú de la fila, publica un missatge de prova al canal: vegeu [Provar un canal](testing.html).
