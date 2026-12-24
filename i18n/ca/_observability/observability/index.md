---
layout: default
title: "Les pàgines d'observabilitat"
nav_order: 1
permalink: /observability/
translated_from: 9bea52afbe343cc1db8d0e6be065a06cd832d711
---

# Les pàgines d'observabilitat
{: .no_toc }

Com va la instància ara, i què hi ha passat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les pàgines

Des de la 7.13.0, **Observabilitat** a la capçalera obre les pàgines que mostren com va la instància i què hi ha passat. Allà no s'hi configura res: això continua a **Configuració**. Cada pàgina necessita una [opció de rol](../repositories/role-options.html):

| Pàgina | Què mostra | Opció de rol |
|---|---|---|
| [**Resum**](summary.html) | Què s'executa ara, com ha anat el dia i què requereix atenció | `showObservability` |
| [**Topologia**](topology.html) | Els nodes controladors, els runners i els builders, i com està connectat cadascun | `showObservability` |
| [**Recursos**](resources.html) | La CPU, la memòria i el disc que fa servir el servidor | `showObservability` |
| [**Estat**](status.html) | La salut de la instància i dels sistemes dels quals depèn | `showObservability` |
| [**Registre d'auditoria**](audit-log.html) | Qui ha canviat què, i si estava permès | `showAuditLog` |
| [**Registre del servidor**](../production/logs.html) | El registre propi del servidor, per resoldre problemes | `showLogs` |

`showSettings` les obre totes excepte **Registre del servidor**, que sempre necessita `showLogs`. Abans de la 7.13.0, **Estat**, **Registre d'auditoria** i **Registre del servidor** eren a **Configuració**.

---

## Per a altres eines

Un sistema de supervisió, una eina de traces o un SIEM rep les seves dades sense aquestes pàgines:

| Pàgina | Què mostra |
|---|---|
| [Supervisió](../production/monitoring.html) | Sondes de salut i mètriques de Prometheus |
| [Traces](../production/tracing.html) | Una traça OpenTelemetry de cada tasca |
| [Syslog](../production/logs.html#syslog) | El registre del servidor i les entrades d'auditoria, enviats a mesura que s'escriuen |
