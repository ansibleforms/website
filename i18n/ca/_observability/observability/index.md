---
layout: default
title: "Les pàgines d'observabilitat"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# Les pàgines d'observabilitat
{: .no_toc }

Com va la instància ara, i què hi ha passat
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Les pàgines

Des de la 7.13.0, **Observabilitat** a la capçalera obre les pàgines que mostren com va la instància i què hi ha passat. Allà no s'hi configura res: això continua a **Configuració**. Des de la 7.14.0 estan en cinc grups:

| Grup | Pàgina | Què mostra |
|---|---|---|
| **Visió general** | [**Resum**](summary.html) | Què requereix atenció, les tasques d'un període i el sistema d'un cop d'ull |
| | [**Tasques**](jobs.html) | Les tasques programades, en execució i en espera ara, i les que han acabat en un període |
| | [**Topologia**](topology.html) | Els nodes controladors, els runners i els builders, i com està connectat cadascun |
| | [**Estat**](status.html) | La salut de la instància i dels sistemes dels quals depèn |
| **Anàlisi** | [**Execucions de formularis**](insights.html#form-runs) | Quantes vegades s'executa cada formulari, quantes execucions acaben bé i quant triguen |
| | [**Canvis als hosts**](insights.html#host-changes) | Què han canviat les tasques a cada host |
| | [**Errors als hosts**](insights.html#host-failures) | Què ha fallat a cada host, i per què |
| | [**Aprovacions**](insights.html#approvals) | Com va acabar cada aprovació, qui la va decidir i quant va esperar la seva tasca |
| **Recursos** | [**Còmput**](resources.html#compute) | La CPU que fa servir el servidor |
| | [**Memòria**](resources.html#memory) | La memòria que fa servir el servidor |
| | [**Xarxa**](resources.html#network) | Les peticions HTTP que el servidor rep i fa |
| | [**Emmagatzematge**](resources.html#storage) | L'espai al disc, i la mida de cada carpeta persistent |
| **Connexions** | [**Repositoris**](connections.html#repositories) | Els pulls i els pushes, i per què alguns han fallat |
| | [**Runners**](connections.html#runners) | Si els runners donen l'abast amb les tasques |
| | [**Builders**](connections.html#builders) | El mateix per als builders |
| | [**Notificacions**](connections.html#notifications) | Les notificacions enviades, les que no, i per què |
| **Registres** | [**Registre d'auditoria**](audit-log.html) | Qui ha canviat què, i si estava permès |
| | [**Registre del servidor**](../production/logs.html#the-server-log-page) | El registre propi del servidor, per resoldre problemes |

A la 7.13 hi havia **Resum**, **Topologia**, **Recursos** (una sola pàgina), **Estat** i els dos registres. Abans de la 7.13.0, **Estat**, **Registre d'auditoria** i **Registre del servidor** eren a **Configuració**.

---

## Qui les veu

Cada pàgina necessita una [opció de rol](../repositories/role-options.html):

| Opció de rol | Què obre |
|---|---|
| `showObservability` | Totes les pàgines menys els dos registres |
| `showAuditLog` | **Registre d'auditoria** |
| `showLogs` | **Registre del servidor** |

`showSettings` les obre totes excepte **Registre del servidor**, que sempre necessita `showLogs`. Un usuari que no pot veure les tasques de tots els usuaris (`showAllJobLogs`) només veu les seves pròpies tasques, i les que esperen una aprovació que pot donar, a **Resum**, **Tasques**, les pàgines d'Anàlisi i **Notificacions**.

---

## El període

Des de la 7.14.0 un desplegable al costat del títol tria els dies que mostra una pàgina. **Topologia** i **Estat** no en tenen, perquè mostren com van les coses ara:

| Opció | Què abasta |
|---|---|
| **Avui** | Des de mitjanit; una pàgina s'obre amb aquesta opció |
| **Aquesta setmana**, **La setmana passada** | Una setmana comença en dilluns |
| **Aquest mes**, **El mes passat** | Un mes natural |
| **Últims 90 dies** | Tots els dies conservats, de manera que el nombre depèn de quant temps es conserven les dades d'aquella pàgina, 365 dies com a màxim |

Els dies són els de la zona horària de les teves [preferències](../profile/preferences.html). Només **Registre del servidor** els compta a la zona horària del registre, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Targetes, gràfic i taula

Les pàgines amb un període es llegeixen igual, excepte **Resum** i **Tasques**, que tenen una disposició pròpia:

* **Les targetes** contenen les xifres del període, comparades amb el període anterior. Un període que no ha acabat es compara amb la mateixa part de l'anterior, per tant aquesta setmana fins ara amb la setmana passada fins al mateix moment. Un guió vol dir que el període anterior no es conserva sencer.
* **El gràfic** té una barra per a cada dia, o per a cada hora quan el període és d'un sol dia. Un clic en una barra hi limita les targetes i la taula. A **Còmput**, **Memòria**, **Xarxa**, **Runners** i **Builders**, un clic en un dia també en mostra les hores, i **Tots els dies** torna enrere.
* **Una fila** de les pàgines d'Anàlisi, de **Repositoris** i de **Notificacions** també es pot clicar: les targetes i el gràfic mostren llavors només aquella fila.
* Un segon clic a la mateixa barra o fila, un clic al costat o Escape torna a mostrar tot el període.
* **La cerca** mira a totes les columnes, i un clic a la capçalera d'una columna n'obre el [menú](../jobs/#the-jobs-page), per ordenar i filtrar.
* **Columnes** amaga i mostra columnes, i **Exporta a CSV** desa les files que deixen la cerca i els filtres.

Les pàgines d'Anàlisi i **Notificacions** llegeixen com a màxim les últimes 1000 files del període, i ho diuen quan n'hi ha més: tria un període més curt per veure les altres. **Execucions de formularis** no té aquest límit.

---

## Quant temps es conserven les dades

El que mostren les pàgines ve de llocs diferents, cadascun amb el seu propi límit d'antiguitat:

| Pàgines | Es conserva |
|---|---|
| **Resum**, **Tasques**, **Execucions de formularis**, **Canvis als hosts**, **Errors als hosts** | Tant com les tasques: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), 90 dies per defecte |
| **Aprovacions**, les pàgines de Recursos, les pàgines de Connexions | 90 dies, registrades des de la 7.14.0 |
| **Registre d'auditoria** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), 365 dies per defecte |
| **Registre del servidor** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), 90 dies per defecte |

---

## Com es desactiva

Des de la 7.14.0 l'interruptor **Observabilitat** a **Configuració > Aparença > Enllaços** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), activat per defecte) amaga les pàgines per a tothom, també per als admins. S'aplica sense reiniciar.

Els dos registres es mantenen per a qui els pot llegir, i l'enllaç de la capçalera s'anomena llavors **Registres**. Mentre està desactivat, no s'afegeix res a l'historial de les aprovacions, dels recursos i de les connexions. El que s'havia registrat abans s'elimina igualment al cap de 90 dies.

---

## Per a altres eines

Un sistema de supervisió, una eina de traces o un SIEM rep les seves dades sense aquestes pàgines:

| Pàgina | Què mostra |
|---|---|
| [Supervisió](../production/monitoring.html) | Sondes de salut i mètriques de Prometheus |
| [Traces](../production/tracing.html) | Una traça OpenTelemetry de cada tasca |
| [Syslog](../production/logs.html#syslog) | El registre del servidor i les entrades d'auditoria, enviats a mesura que s'escriuen |
