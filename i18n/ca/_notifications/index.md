---
layout: default
title: "Què s'envia"
nav_order: 1
permalink: /notifications/
translated_from: d1b166d8b1dfcd52317b257df2b7c905e52b3bd1
---

# Què s'envia
{: .no_toc }

Cada missatge que envia AnsibleForms, quan i a qui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Missatges sobre tasques

Un formulari pot explicar a la gent com van les seves tasques. Les seves notificacions envien novetats per correu, Slack, Microsoft Teams, Telegram o un webhook: quan una tasca acaba amb un estat donat, o quan li passa alguna cosa, com ara el seu llançament o la seva aprovació. Una execució nocturna de pegats que falla pot enviar un correu a l'equip d'operacions i publicar al seu canal de Teams, mentre que una que surt bé no diu res. Vegeu [Notificacions de tasques](jobs.html).

---

## Sol·licituds d'aprovació

Una tasca que necessita una aprovació la demana. L'`approval` del formulari indica les adreces de correu i els canals als quals es demana, per a cada etapa quan l'aprovació en té diverses, i cada etapa es demana quan comença. Des de la 7.12.0 el missatge porta **Aprova** i **Rebutja**, que obren la revisió de la tasca a AnsibleForms amb aquesta opció preparada, així que un aprovador decideix en dos clics des d'un correu o un xat; amb una aplicació de Slack es vota al mateix Slack. Un cop decidida l'etapa, Slack i Teams reben un breu seguiment que diu qui l'ha decidit i quan; el missatge de Telegram o d'una aplicació de Slack s'edita per dir-ho. Vegeu [Sol·licituds d'aprovació](approvals.html).

---

## A l'aplicació

Alguns avisos no surten mai d'AnsibleForms. La campana de la capçalera compta el que t'espera, com ara una tasca pendent de la teva aprovació, una tasca en pausa o un pull d'un repositori que ha fallat; segueix els teus rols i no necessita cap ajust. Les notificacions d'escriptori apareixen al navegador quan acaba una tasca que has llançat o quan una tasca espera la teva aprovació; les actives a **Perfil > Notificacions**. Vegeu [A l'aplicació](in-the-app.html).

---

## Per on s'envia

Els correus i els missatges de xat surten pels [canals de notificació](../notification-channels.html) que un admin afegeix a **Connexions > Notificacions**: servidors de correu, Microsoft 365, Slack, Microsoft Teams, Telegram i webhooks. Un formulari anomena un canal pel seu nom, així que el webhook o la contrasenya d'un canal es canvien en un sol lloc. Els canals també es poden guardar en un repositori o al config seed, tal com es descriu a [Com a codi](as-code.html).

Un missatge que no es pot enviar s'escriu al registre. Mai no fa fallar una tasca ni una aprovació. Els correus sobre tasques i aprovacions necessiten l'**URL arrel pública** (**Sistema > General**, pestanya **Servidor**): mentre és buida, no se n'envia cap.
