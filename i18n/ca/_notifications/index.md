---
layout: default
title: Què s'envia
nav_order: 1
permalink: /notifications/
translated_from: 967ee22691da03037f4922cfd4e1802f8f1ed961
---

# Què s'envia
{: .no_toc }

Cada missatge que envia AnsibleForms, quan i a qui
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Missatges sobre jobs

Un formulari pot explicar a la gent com van els seus jobs. Les seves notificacions envien novetats per correu, Slack, Microsoft Teams, Telegram o un webhook: quan un job acaba amb un estat donat, o quan li passa alguna cosa, com ara el seu llançament o la seva aprovació. Una execució nocturna de pegats que falla pot enviar un correu a l'equip d'operacions i publicar al seu canal de Teams, mentre que una que surt bé no diu res. Vegeu [Notificacions de jobs](jobs.html).

---

## Sol·licituds d'aprovació

Un job que necessita una aprovació la demana. L'`approval` del formulari indica les adreces de correu i els canals als quals es demana, per a cada etapa quan l'aprovació en té diverses, i cada etapa es demana quan comença. Des de la 7.12.0 el missatge porta **Aprova** i **Rebutja**, que obren la revisió del job a AnsibleForms amb aquesta opció preparada, així que un aprovador decideix en dos clics des d'un correu o un xat. Un cop decidida l'etapa, Slack i Teams reben un breu seguiment que diu qui l'ha decidit i quan, i el missatge de Telegram s'edita per dir-ho. Vegeu [Sol·licituds d'aprovació](approvals.html).

---

## A l'aplicació

Alguns avisos no surten mai d'AnsibleForms. La campana de la capçalera compta el que t'espera, com ara un job pendent de la teva aprovació, un job en pausa o un pull d'un repositori que ha fallat; segueix els teus rols i no necessita cap ajust. Les notificacions d'escriptori apareixen al navegador quan acaba un job que has llançat o quan un job espera la teva aprovació; les actives a **Perfil > Preferències**. Vegeu [A l'aplicació](in-the-app.html).

---

## Per on s'envia

Els correus i els missatges de xat surten pels [canals de notificació](../notification-channels.html) que un admin afegeix a **Connexions > Notificacions**: servidors de correu, Microsoft 365, Slack, Microsoft Teams, Telegram i webhooks. Un formulari anomena un canal pel seu nom, així que el webhook o la contrasenya d'un canal es canvien en un sol lloc. Els canals també es poden guardar en un repositori o al config seed, tal com es descriu a [Com a codi](as-code.html).

Un missatge que no es pot enviar s'escriu al registre. Mai fa fallar un job ni una aprovació.
