---
layout: default
title: "Aprovacions"
nav_order: 5
has_children: true
has_toc: false
translated_from: ba18c917823bc7a7112f5147e4a48d3883fd4a74
---

# Aprovacions
{: .no_toc }

Aprova o rebutja les tasques que t'esperen, i passa les teves aprovacions a algú altre mentre ets fora
{: .fs-6 .fw-300 }

---

Per a tothom que aprova tasques: què t'espera, i qui respon mentre ets fora.

---

## Com funcionen les aprovacions

Un formulari pot demanar una aprovació abans d'executar-se, o entre dos dels seus passos. La seva tasca espera llavors fins que han respost les persones que indica el formulari, i continua o acaba segons la seva resposta.

Pots respondre a l'aplicació, o començar des d'un missatge: des de la 7.12.0 una sol·licitud a Slack, Microsoft Teams, Telegram o el teu correu té **Aprova** i **Rebutja**. Amb una [aplicació de Slack](../notification-channels/slack.html#voting-from-slack) votes a Slack mateix; els altres obren la tasca a AnsibleForms, on ho confirmes (vegeu [On pots respondre](approvals/answering.html#where-you-can-answer)).

Mentre ets fora, una delegació permet que algú altre respongui per tu. Com demana una aprovació un formulari s'explica a [Punts d'aprovació](../forms/approval.html), per a qui crea els formularis.

---

## Què pot fer una aprovació

La versió 7.12.0 va portar tot això. El formulari defineix els aprovadors, les etapes i el temps límit; la resta hi és per a totes les aprovacions:

| Què | Què vol dir per a tu | Més informació |
|---|---|---|
| **Diversos aprovadors (quòrum)** | La tasca espera fins que han aprovat prou persones diferents, com ara 2 de 3 | [Diversos aprovadors](../forms/approval.html#several-approvers) |
| **Etapes** | Un grup aprova després d'un altre, cada etapa amb els seus propis aprovadors i el seu quòrum | [Aprovadors i etapes](../forms/approval.html#approvers-and-stages) |
| **Grups i usuaris** | Els aprovadors s'indiquen per grup o per usuari, a més de per rol | [Aprovadors i etapes](../forms/approval.html#approvers-and-stages) |
| **Temps límit** | Quan ningú no decideix a temps, la tasca es rebutja, o s'aprova, tota sola | [Un temps límit](../forms/approval.html#a-time-limit) |
| **Delegació** | Un usuari, un grup o un rol respon per tu mentre ets fora | [Delegar les teves aprovacions](approvals/delegating.html) |
| **Respondre des d'un missatge** | Slack, Teams, Telegram i el correu porten **Aprova** i **Rebutja** | [On pots respondre](approvals/answering.html#where-you-can-answer) |
| **Comentaris i vots** | Dius per què, i la tasca mostra qui ha votat, quan i en nom de qui | [Qui ha votat](approvals/answering.html#who-voted) |

Dues regles asseguren que s'ho miri una segona persona: des de la 7.3.0 no aproves una tasca que has llançat, i des de la 7.12.0 no aproves dues etapes de la mateixa tasca. Un formulari pot treure qualsevol de les dues.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Respondre una aprovació](approvals/answering.html) | Aprova o rebutja una tasca a l'aplicació, a Slack, o des d'un missatge a Teams, Telegram o el teu correu |
| [Delegar les teves aprovacions](approvals/delegating.html) | Deixa que algú altre aprovi per tu mentre ets fora |
| [Gestionar les delegacions](approvals/managing.html) | Qui pot delegar, i les delegacions de tots els usuaris |
