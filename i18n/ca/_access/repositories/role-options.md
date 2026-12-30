---
layout: default
title: "Opcions de rol"
parent: "Rols"
nav_order: 4
translated_from: 8bacc8464c010752d84613b4131b1f6b3129273c
---

# Opcions de rol
{: .no_toc }

Què permet un rol als seus membres, i com es combinen les opcions de diversos rols
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors: totes les opcions d'un [rol](roles.html), què permeten i qui les té quan cap rol no diu el contrari.

---

## Les opcions

Les `options` d'un rol activen o desactiven funcions per als seus membres. La pàgina del rol les mostra en cinc grups, cada opció amb una (i) que explica què dona, el mateix text que mostra la vista **Permisos** del perfil:

| Opció | Permet a l'usuari | Predeterminat |
|---|---|---|
| **Configuració** | | |
| `showSettings` | Veure i canviar totes les pàgines de configuració; el registre del servidor i les còpies de seguretat tenen les seves pròpies opcions | Només admins |
| `showAppearanceSettings` | Canviar la configuració d'aparença, sense la resta de la configuració (des de la 7.3.0) | Desactivat |
| `showAccessSettings` | Gestionar els usuaris, els grups, les delegacions i l'avís legal, fins als seus propis permisos, sense la resta de la configuració (des de la 7.13.0) | Desactivat |
| `showConnectionsSettings` | Gestionar la configuració de connexions (credencials, runners i més), i SSH, l'assistent de xat i MCP, sense la resta de la configuració (des de la 7.3.0) | Desactivat |
| `allowBackupOps` | Fer còpies de seguretat de la base de dades i restaurar-la | Només admins |
| **Observabilitat** | | |
| `showObservability` | Veure totes les [pàgines d'observabilitat](../observability/) menys els dos registres, sense la configuració (des de la 7.13.0) | Només admins |
| `showLogs` | Veure el registre del servidor | Només admins |
| `showAuditLog` | Veure el registre d'auditoria, sense la resta de la configuració (des de la 7.3.0) | Només admins |
| **Dissenyador** | | |
| `showDesigner` | Veure i utilitzar el dissenyador | Només admins |
| `allowFormDesign` | Editar els formularis, les categories i les constants al dissenyador. Sense aquesta opció, només lectura (des de la 7.3.0) | Activat |
| `designAllForms` | Veure i editar tots els formularis al dissenyador. Sense aquesta opció, només els formularis dels rols de l'usuari (des de la 7.5.0) | Activat |
| `allowPlaybookDesign` | Editar els playbooks al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `designAllPlaybooks` | Veure i editar tots els playbooks al dissenyador. Sense aquesta opció, només els que fan servir els formularis de l'usuari o que cap formulari fa servir encara (des de la 7.5.0) | Activat |
| `allowWorkflowDesign` | Editar els workflows al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `designAllWorkflows` | Veure i editar tots els workflows al dissenyador. Sense aquesta opció, només els que fan servir els formularis de l'usuari o que cap formulari fa servir encara (des de la 7.5.0) | Activat |
| `allowInventoryDesign` | Editar els inventaris al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `allowVarsFileDesign` | Editar els fitxers de variables al dissenyador: desar-los, crear-los, treure'ls i fer-ne push. Sense aquesta opció, només lectura | Activat |
| `allowRteDesign` | Editar els [entorns d'execució](../rte/designer.html) al dissenyador. Sense aquesta opció, només lectura (des de la 7.8.0) | Activat |
| `allowRteBuild` | Construir els entorns d'execució en un [builder](../rte/builder.html) (des de la 7.8.0) | Només admins |
| `manageBuilders` | Afegir, canviar, aprovar, rebutjar i treure builders (des de la 7.8.0). Abans de la 7.14.0 el servidor només acceptava aquestes accions d'un admin | Només admins |
| **Tasques** | | |
| `showJobs` | Veure la pàgina de tasques | Activat |
| `showAllJobLogs` | Veure les tasques de tots els usuaris, no només les seves | Només admins |
| `manageAllJobs` | Avortar, suprimir i tornar a llançar les tasques de tots els usuaris; suprimir i tornar a llançar també necessiten les dues opcions següents (des de la 7.3.0). Des de la 7.14.0 les tasques d'un formulari amb `abortable: false` només les avorta un admin | Només admins |
| `showExtravars` | Veure les extravars d'un formulari i d'una tasca | Activat |
| `showDebugButtons` | Veure els botons de depuració d'un formulari | Activat |
| `showArtifacts` | Veure els artefactes d'una tasca: el que retorna una tasca d'AWX, o el que un playbook ha recollit amb `set_stats` | Activat |
| `allowVerboseMode` | Executar tasques en mode detallat | Activat |
| `allowCheckMode` | Executar tasques en [mode check](../jobs/actions.html#check-mode), una simulació (a partir de la 7.13.0) | Activat |
| `allowJobRelaunch` | Tornar a llançar una tasca amb les dades del formulari d'una execució anterior | Només admins |
| `allowJobDeletion` | Suprimir tasques: les seves, o les de tots els usuaris amb `manageAllJobs`. Sense aquesta opció, l'historial de tasques es conserva sencer (des de la 7.3.0) | Activat |
| `allowScheduledJobs` | Crear i gestionar programacions recurrents i puntuals, a la pàgina **Programacions** (vegeu l'avís més avall) | Només admins |
| `allowPlannedJobs` | Planificar una tasca perquè s'executi una vegada a una hora fixada (**Executa més tard**) | Activat |
| `allowStoredJobs` | Desar les dades d'un formulari i tornar-les a carregar més tard | Activat |
| `allowStoredJobsShare` | Compartir una [tasca desada](../jobs/stored-jobs.html) amb altres usuaris, que la carreguen des del formulari; continua sent seva (des de la 7.5.0) | Només admins |
| `allowStoredJobsViewAll` | Veure i carregar les tasques desades que han compartit altres usuaris (des de la 7.5.0) | Només admins |
| `allowFileUploads` | Pujar fitxers mitjançant els camps de fitxer d'un formulari (des de la 7.3.0) | Activat |
| `allowApprovalDelegation` | Cedir les seves aprovacions a un altre usuari durant un temps, a [Perfil > Aprovacions](../profile/approvals/delegating.html) (des de la 7.12.0) | Activat |
| **Accés i integracions** | | |
| `admin` | Ser administrador, com els membres del rol `admin`: tots els formularis, el dissenyador, la configuració i els usuaris (des de la 7.6.0) | Desactivat; sempre activat per a `admin`, mai per a `default` |
| `allowLogin` | Iniciar sessió a AnsibleForms | Activat |
| `allowChat` | Utilitzar l'[assistent de xat](../chat/), quan està activat | Activat |
| `allowMcp` | Utilitzar el [servidor MCP](../mcp/) des d'un agent d'IA, quan està activat | L'`allowChat` del rol |
| `allowApiTokens` | Crear [tokens d'API](../profile/api-token.html) per a scripts, fins a la durada màxima que permet la instància (des de la 7.3.0) | Només admins |
| `extendedTokenExpiration` | Crear també tokens d'API que no caduquen mai; necessita `allowApiTokens` | Desactivat |

---

## Opcions que n'inclouen d'altres

Algunes opcions n'inclouen d'altres, i la pàgina del rol mostra les incloses activades i en gris:

- **`showSettings`** també dona `showAppearanceSettings`, `showAccessSettings`, `showConnectionsSettings`, `showObservability` i `showAuditLog`.
- **`manageAllJobs`** també dona `showAllJobLogs`, ja que actuar sobre les tasques de tots els usuaris vol dir veure-les.
- **Les opcions de disseny** només compten amb `showDesigner`, i `extendedTokenExpiration` només amb `allowApiTokens`.
- **`allowStoredJobsShare`** i **`allowStoredJobsViewAll`** només tenen efecte amb `allowStoredJobs`.

Fins a la 7.2.0, `showAllJobLogs` també permetia a l'usuari avortar i suprimir les tasques que mostrava; des de la 7.3.0 això requereix `manageAllJobs`. Un rol d'abans de la 7.3.0 amb `extendedTokenExpiration` i sense `allowApiTokens` rep `allowApiTokens`, de manera que conserva els seus tokens.

`designAllForms`, `designAllPlaybooks` i `designAllWorkflows` estan sempre activades per als admins, i el que el dissenyador mostra a un usuari sense aquestes opcions es descriu a [Dissenyadors limitats](../designer/#limited-designers).

`admin` fa administradors els usuaris d'un rol sigui quin sigui el seu nom: reben el rol `admin` en iniciar sessió, amb els seus valors predeterminats. Només un administrador l'activa en un rol que té membres, o afegeix membres a un rol així, i es rebutja desar uns rols que traurien l'administració a l'administrador que els desa.

---

## Com es combinen diversos rols

**Només admins** vol dir activat per als usuaris que tenen el rol `admin`, i desactivat per a tota la resta. Quan un usuari coincideix amb diversos rols, les opcions es combinen així:

- **Entre els rols de l'usuari**, una opció només està activada quan tots els rols que la defineixen hi estan d'acord: un `false` explícit guanya. `admin` és l'excepció: n'hi ha prou amb un rol que la doni.
- **El rol `default`** completa les opcions que no defineix cap dels altres rols de l'usuari, de manera que pot contenir valors predeterminats per a tothom.
- **Les opcions que no es defineixen enlloc** prenen el valor predeterminat de la taula.

`showExtraVars`, amb V majúscula, s'accepta com una altra grafia de `showExtravars`; quan qualsevol de les dues és `false`, l'opció està desactivada.

---

## Opcions que cal concedir amb cura

Dues opcions poden fer més mal del que suggereix el seu nom, una pel que dona i l'altra pel que treu.

{: .warning }
> Tracta `allowScheduledJobs` com una opció de nivell d'admin. Les programacions no pertanyen a l'usuari que les ha creat: tots els usuaris amb l'opció veuen i poden canviar totes les programacions. A més, una programació s'executa amb drets d'admin, per a qualsevol formulari, sigui quin sigui l'accés del creador. Concedeix-la només a rols en què confiaries com a admins.

{: .warning }
> `allowLogin: false` al rol `default` deixa fora tots els usuaris els altres rols dels quals no defineixen `allowLogin: true`, inclosos els admins. Torna-la a concedir als rols que han de poder iniciar sessió abans de desar. L'aplicació rebutja un desament que trauria l'inici de sessió o la configuració a l'admin que desa, però no als altres admins, i un canvi fet a git no es comprova.
