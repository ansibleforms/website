---
layout: default
title: "Respondre una aprovació"
parent: "Aprovacions"
nav_order: 1
translated_from: 16ac16af03f0b2145e691a5a13d33168d1b54aef
---

# Respondre una aprovació
{: .no_toc }

Aprova o rebutja una tasca a l'aplicació, a Slack, o des d'un missatge a Teams, Telegram o el teu correu
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tothom que aprova tasques: on t'arriben les sol·licituds, com respondre, i què fa la teva resposta.

---

## Les tasques que t'esperen

Un formulari pot tenir un [punt d'aprovació](../../forms/approval.html): la seva tasca s'hi atura, en l'estat `approve`, fins que han respost les persones que indica. Te n'assabentes en diversos llocs:

- **La campana** de la capçalera compta les tasques que esperen una aprovació que pots donar (vegeu [A l'aplicació](../../notifications/in-the-app.html)).
- **Tasques > Esperant aprovació** les llista.
- **Una notificació d'escriptori**, si les has activat (vegeu [Notificacions](../notifications.html)).
- **Un missatge** a Slack, Microsoft Teams, Telegram o el teu correu, quan el formulari n'hi envia un.

---

## On pots respondre

Des de la 7.12.0 un missatge també porta **Aprova** i **Rebutja**, així que pots començar des d'on el llegeixis:

| On | Què fan Aprova i Rebutja |
|---|---|
| **L'aplicació** | Decideixen a la revisió de la tasca, amb un comentari si vols |
| **Slack**, mitjançant una aplicació de Slack | Voten a Slack mateix, després que Slack et demani que ho confirmis |
| **Slack**, mitjançant un webhook | Obren la revisió de la tasca a AnsibleForms, on ho confirmes |
| **Microsoft Teams** | Obren la revisió de la tasca a AnsibleForms, on ho confirmes |
| **Telegram** | Obren la revisió de la tasca a AnsibleForms, on ho confirmes; són enllaços dins del text |
| **Correu** | Obren la revisió de la tasca a AnsibleForms, on ho confirmes |
| **Una notificació d'escriptori**, a Chrome i Edge | Voten a l'instant, sense obrir l'aplicació |

Si no tens la sessió iniciada, un enllaç et porta primer a l'inici de sessió i després a la revisió. Un enllaç d'una aprovació que ja està decidida ho diu i no canvia res.

Un admin tria com funciona Slack quan afegeix el canal (vegeu [Votar des de Slack](../../notification-channels/slack.html#voting-from-slack)). Per votar a Slack, el teu compte de Slack necessita la mateixa adreça de correu que el teu usuari d'AnsibleForms. Si inicies sessió a través d'un directori o de l'inici de sessió únic, cal que ja hagis iniciat sessió a AnsibleForms alguna vegada. L'aspecte de cada missatge és a [Sol·licituds d'aprovació](../../notifications/approvals.html).

---

## Aprovar o rebutjar

**Revisar l'aprovació**, a la pàgina de la tasca o al menú de la seva fila, mostra què es demana, el formulari, qui ha llançat la tasca i quan. També mostra quantes aprovacions té fins ara i quan caduca, si el formulari ho defineix o, des de la 7.14.0, si la instància té un [límit de temps](../../forms/approval.html#a-time-limit).

| Resposta | Què passa |
|---|---|
| **Aprova** | La tasca continua, o espera els altres aprovadors o la seva etapa següent |
| **Rebutja** | La tasca acaba com a `rejected`, hagin dit el que hagin dit els altres aprovadors. En un [workflow](../../workflows/running.html#approvals) només falla l'aprovació, i el workflow continua pels seus enllaços *si falla* |

Des de la 7.12.0 pots afegir un **Comentari**, com ara un número de tiquet o el motiu d'un rebuig. Es guarda amb el teu vot. Un vot des de Slack o des d'una notificació d'escriptori no té comentari.

Votes una sola vegada en una aprovació, i després no pots canviar el vot.

---

## Què no pots aprovar

A un aprovador se li pot denegar l'aprovació en dos casos, perquè més d'una persona es miri una tasca:

- **Una tasca que has llançat tu mateix**, tret que el seu formulari defineixi `allowSelf`. Si n'ets un dels aprovadors, encara la pots rebutjar, per retirar-la.
- **Una segona etapa de la mateixa tasca** (des de la 7.12.0), quan n'has aprovat una d'anterior, tret que el seu formulari defineixi `allowSameApprover`.

Cap dels dos casos no s'aplica a un admin, que pot aprovar qualsevol tasca.

---

## Diversos aprovadors, etapes i temps límit

Des de la 7.12.0 un formulari pot demanar més d'una resposta, o una resposta a temps:

- **Diversos aprovadors**: la tasca espera fins que han aprovat prou persones diferents, com ara 2 de 3. N'hi ha prou amb un rebuig per denegar-la.
- **Etapes**: un grup aprova després d'un altre, com ara un cap d'equip i després els DBA. Se't demana quan comença la teva etapa.
- **Un temps límit**: quan ningú no decideix a temps, la tasca es rebutja o s'aprova tota sola, segons digui el formulari.

Mentre ets fora, algú altre pot respondre per tu: vegeu [Delegar les teves aprovacions](delegating.html). Com defineix un formulari la resta és a [Punts d'aprovació](../../forms/approval.html#approvers-and-stages).

---

## Qui ha votat

Des de la 7.12.0 la pàgina de la tasca llista els **Vots**: qui ha aprovat o rebutjat, quan, en nom de qui si era un delegat, i el seu comentari. Amb etapes, mostra cada etapa i en quin punt és.

La sortida de la tasca també ho diu, com ara `approved by maria, 1 of 2`, i `in Slack` per a un vot fet allà. Telegram, i Slack quan funciona amb la seva aplicació, editen el seu missatge a cada vot; Teams i un webhook de Slack reben un missatge breu quan es decideix una etapa.

Els vots sobreviuen a la tasca: es conserven quan la neteja l'elimina. Un admin, o qualsevol que pugui veure el registre d'auditoria, els llegeix tots a l'API amb `GET /api/v2/approval-votes`.
