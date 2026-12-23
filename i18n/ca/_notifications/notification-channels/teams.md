---
layout: default
title: "Microsoft Teams"
parent: "Canals"
nav_order: 4
translated_from: 2f925084e9927c555812bd909b3a3f6fd2caa024
---

# Microsoft Teams
{: .no_toc }

Una targeta en un canal de Teams, mitjançant un webhook de Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Per a què serveix

Un canal de Microsoft Teams publica targetes en un canal d'un equip, per exemple el canal General de l'equip d'Operacions: una execució nocturna de pegats que falla, o una sol·licitud d'aprovació amb botons. AnsibleForms publica mitjançant un webhook de Workflows, una adreça secreta que Teams et dona per a aquest canal, així que Teams mai no necessita arribar a AnsibleForms.

---

## Crear el webhook a Teams

El webhook és un workflow del canal:

1. A Teams, al canal, obre **...** i tria **Workflows**.
2. Tria **Post to a channel when a webhook request is received**, posa-li un nom i confirma l'equip i el canal.
3. Copia la URL que mostra el workflow un cop creat.

Cada canal de Teams necessita el seu propi workflow: per a dos canals, afegeix dos workflows i dos canals a AnsibleForms.

---

## Afegir-lo

A **Connexions > Notificacions**, **Afegeix un canal de notificació**, posa-li un nom com ara `ops-teams` i tria el tipus **Microsoft Teams**. El pas **Webhook** demana una sola cosa, el **Webhook**: enganxa-hi la URL que has copiat.

Qualsevol que tingui aquesta adreça pot publicar al teu canal, així que AnsibleForms la tracta com un secret: es desa xifrada i no es torna a mostrar un cop desada. Per canviar-la, enganxa'n una de nova.

---

## Què publica

Cada missatge és una Adaptive Card amb el títol en negreta, el text i botons a sota:

- Una [notificació de tasca](../notifications/jobs.html) té un botó, cap a la tasca.
- Una [sol·licitud d'aprovació](../notifications/approvals.html) té, des de la 7.12.0, **Aprova**, **Rebutja** i **Obre la tasca**. Aprova i Rebutja obren la revisió de la tasca a AnsibleForms amb aquesta opció preparada; l'aprovador encara ho confirma allà, després d'iniciar la sessió si cal. Teams no pot recollir un vot dins de la mateixa targeta sense un bot al qual Microsoft truqui en una adreça pública, cosa que AnsibleForms no necessita.
- Quan es decideix una etapa d'aprovació, arriba una breu targeta de seguiment, com ara "Job 42: approved by maria at 10:42", amb un botó cap a la tasca (des de la 7.12.0). Una targeta publicada no es pot canviar, així que el seguiment és com el canal s'assabenta del resultat.

Sense **URL arrel pública** (**Sistema > General**, pestanya **Servidor**) les targetes no porten botons, ja que no hi ha cap adreça a la qual enllaçar.

---

## Com a codi

En un repositori o al config seed, el webhook ve d'una variable d'entorn, així que mai no és a git:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Vegeu [Com a codi](../notifications/as-code.html).

---

## Provar

**Envia una prova**, a la pàgina del canal o al menú de la fila, publica una targeta de prova al canal de Teams. La prova fa servir el canal tal com està desat, així que desa primer els canvis, i funciona en un canal desactivat. Si falla, el diàleg diu per què.
