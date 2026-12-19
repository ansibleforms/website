---
layout: default
title: Notificacions
nav_order: 1
permalink: /notifications/
translated_from: 88763d0ad478a07ded674cf26098f2d275df30e2
---

# Notificacions
{: .no_toc }

Què diu AnsibleForms a qui, quan, i per on ho envia
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Què s'envia

AnsibleForms informa dels jobs de tres maneres: un correu o missatge de canal que demana un formulari, una sol·licitud d'aprovació, i el que es mostra a la mateixa aplicació.

| Què | Quan | A qui | Es defineix a |
|---|---|---|---|
| [Notificacions de jobs](jobs.html) | Un job acaba, o li passa alguna cosa (llançat, aprovat, eliminat...) | Els `recipients` i `channels` del formulari | Les `notifications` del formulari |
| [Sol·licituds d'aprovació](approvals.html) | Un job espera una aprovació, a cada etapa; un breu seguiment quan l'etapa es decideix | Les `notifications` i `channels` de l'aprovació | L'`approval` del formulari |
| [La campana](in-the-app.html#the-bell) | Alguna cosa t'espera: un job en pausa, una aprovació, un runner, un pull fallit | Tu, a la capçalera | Res: segueix els teus rols |
| [Notificacions d'escriptori](in-the-app.html#desktop-notifications) | Un job que has llançat acaba, un job espera la teva aprovació | Tu, en aquest navegador | **Perfil > Preferències** |

---

## Per on s'envia

Els correus i missatges de canal surten pels [canals de notificació](../notification-channels.html) que un admin afegeix a **Connexions > Notificacions**: servidors de correu, Microsoft 365, Slack, Microsoft Teams, Telegram i webhooks. Un formulari els anomena pel nom. També es poden guardar en un repositori o al config seed: vegeu [Com a codi](as-code.html).

Una notificació que no es pot enviar s'escriu al registre; mai fa fallar un job ni una aprovació.

---

## En aquesta secció

| Pàgina | Què cobreix |
|---|---|
| [Canals de notificació](../notification-channels.html) | Els servidors de correu i canals de xat, una pàgina per tipus |
| [Notificacions de jobs](jobs.html) | Les `notifications` d'un formulari: qui s'assabenta dels seus jobs, i quan |
| [Sol·licituds d'aprovació](approvals.html) | Demanar una aprovació, Aprova i Rebutja des del missatge, el seguiment |
| [A l'aplicació](in-the-app.html) | La campana i les notificacions d'escriptori |
| [Com a codi](as-code.html) | Els canals en un repositori o al config seed |
