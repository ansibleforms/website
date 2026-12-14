---
layout: default
title: Tasques
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: cb77eb500e01b9b74f09797e0a0f0908211abafd
---

# Tasques
{: .no_toc }

Segueix, avorta, rellança, aprova i suprimeix les tasques que inicien els teus formularis
{: .fs-6 .fw-300 }

---

Per a tothom qui llança formularis: què és una tasca, on trobar-la i qui la pot veure.

---

## Què és una tasca

Una tasca és una execució d'un formulari: AnsibleForms la registra amb el seu estat, les seves extravars i la seva sortida tan bon punt s'envia el formulari. Cada tasca conserva:

* el **formulari** que ha executat i l'**usuari** que l'ha llançada (amb el tipus d'usuari, com ara `local` o `ldap`);
* el seu **tipus de tasca** i el seu **estat**, i la seva **hora d'inici** i **hora de finalització**;
* la seva **sortida**, les extravars i les credencials amb què s'ha executat, i els valors dels camps introduïts al formulari.

Un formulari multipas crea una tasca per al formulari i una tasca per a cada pas. Els passos estan enllaçats a la tasca principal i es mostren a sota.

Les mateixes tasques es poden llançar, seguir i gestionar a través de l'[API REST](../api/jobs.html).

---

## La pàgina Tasques

L'enllaç **Tasques** de la capçalera obre la llista de totes les tasques, de la més recent a la més antiga (`/jobs/all`). La pàgina i el seu enllaç es mostren als usuaris el rol dels quals defineix l'[opció de rol](../repositories/roles.html#role-options) `showJobs`.

![La llista de tasques](../assets/screenshots/job-log.jpg)

El menú de l'esquerra ordena les tasques en el temps, amb el nombre de tasques de cada entrada; una entrada d'estat filtra la llista per aquest estat:

| Secció | Entrada del menú | Mostra |
|---|---|---|
| **Passat** | **Correctes** | Tasques amb l'estat `success` |
| | **Fallides** | Tasques amb l'estat `failed` |
| | **Avortades** | Tasques amb l'estat `aborted` |
| | **Rebutjat** | Tasques amb l'estat `rejected` |
| | **Abandonat** | Tasques amb l'estat `abandoned` |
| **Present** | **En execució** | Tasques amb l'estat `running` |
| | **En pausa** | Tasques amb l'estat `paused`, a partir de la 7.10.0 (vegeu [Posar tasques en pausa](pausing.html)) |
| | **Esperant aprovació** | Tasques amb l'estat `approve`; el comptador es torna taronja quan n'hi ha una d'esperant |
| **Futur** | **Programats** | La pàgina [Programacions](schedules.html) (opció de rol `allowScheduledJobs`) |
| | **Desats** | La pàgina [Tasques desades](stored-jobs.html) (opció de rol `allowStoredJobs`) |
| | **Sistema** | La pàgina [Processos del sistema](system-tasks.html), des de la 7.8.0 (opció de rol `showSettings`, administradors) |

El menú no té cap entrada per a totes les tasques: l'enllaç **Tasques** de la capçalera les mostra totes, incloses les tasques `warning`.

A sobre de la taula, a la línia del títol:

* el **quadre de cerca** conserva les tasques les columnes visibles de les quals contenen el text (sense distingir majúscules i minúscules), o un dels passos de les quals el té com a id o destinació;
* **Suprimeix** (amb el nombre de tasques marcades) suprimeix juntes les tasques marcades a la primera columna;
* **Columnes** mostra o amaga les columnes `id`, `form`, `job type`, `status`, `start time`, `end time`, `duration` i `user`; la durada d'una tasca en execució va comptant;
* **Actualitza** torna a carregar la llista.

La llista carrega les tasques més recents, tantes com indiqui l'opció [`JOBS_LIST_SIZE`](../customization/features.html#env_JOBS_LIST_SIZE) (**Configuració > Sistema > General**, pestanya **Tasques**, `1000` per defecte); les seves pàgines, la cerca i els filtres cobreixen aquestes tasques.

Cada columna es pot ordenar i té el seu propi camp de filtre. Una tasca multipas té una fletxa just abans del seu `form` que desplega els seus passos; un clic a la resta d'una fila obre la tasca.

---

## La campana

Des de la 7.12.0 la campana de la capçalera aplega el que t'espera, amb un comptador vermell del total.

Un clic sempre obre el seu menú, que només mostra les files amb alguna cosa en espera, cadascuna amb un comptador taronja, en aquest ordre:

| Fila | Compta | Visible per a | Un clic obre |
|---|---|---|---|
| **Feines en pausa** | Les tasques en pausa que veus a **En pausa**: totes per a un administrador o un rol amb `showAllJobLogs` o `manageAllJobs`, si no les teves. Una tasca multipas compta un cop, no els seus passos | Els usuaris que veuen la pàgina Tasques | **Tasques > En pausa** |
| **Feines pendents d'aprovació** | Les tasques que esperen una aprovació que un dels teus rols pot donar, totes per a un administrador | Els usuaris que veuen la pàgina Tasques | **Tasques > Esperant aprovació** |
| **Runners pendents d'aprovació** | Els [runners que han demanat unir-se](../runners/list.html#approving-a-runner) | Els rols amb `showSettings` o `showConnectionsSettings` | **Connexions > Runners** |
| **Builders pendents d'aprovació** | Els [builders que han demanat unir-se](../rte/builder.html#joining-the-controller) | Els mateixos | **Connexions > Builders** |
| **Repositoris amb un pull fallit** | Els [repositoris](../repositories/adding.html#the-repositories-page) l'últim pull dels quals ha fallat | Els mateixos | **Connexions > Repositoris** |
| **Repositoris amb un push fallit** | Els repositoris l'últim push dels quals ha fallat | Els mateixos | **Connexions > Repositoris** |

L'etiqueta d'una fila segueix el seu comptador: **Feina en pausa** per a una, **Feines en pausa** per a més, i així a cada fila.

Una fila surt del menú tota sola quan se n'atén la causa: la tasca represa o avortada, la tasca, el runner o el builder aprovat o rebutjat, el pull o el push següent correcte. Els comptadors s'actualitzen en directe, sense recarregar.

Si no hi ha res en espera, la campana no mostra cap comptador i el seu menú mostra una sola línia grisa amb una marca, **Res pendent**.

Fins a la 7.11 la campana només comptava les tasques i els runners pendents d'aprovació, i obria la seva llista quan només n'esperava un dels dos.

---

## Qui veu quines tasques

Les tasques que veu un usuari depenen dels seus rols:

| Usuari | Veu |
|---|---|
| Administrador (rol `admin`) | Totes les tasques |
| Opció de rol `showAllJobLogs` | Totes les tasques |
| Opció de rol `manageAllJobs` (a partir de la 7.3.0) | Totes les tasques, i les pot avortar, suprimir i rellançar |
| Qualsevol altre usuari | Les seves pròpies tasques, i les tasques que esperen una aprovació que indica un dels seus rols |

Fins a la 7.2, qualsevol usuari podia obrir qualsevol tasca pendent d'aprovació, incloses les seves extravars i la seva sortida; a partir de la 7.3.0 només ho poden fer el seu propietari i els seus aprovadors. Veure una tasca no dona dret a totes les accions sobre ella: avortar, suprimir i rellançar la tasca d'un altre usuari requereix ser administrador o tenir `manageAllJobs`, i `showAllJobLogs` només mostra les tasques. Per suprimir també cal `allowJobDeletion`, i per rellançar, `allowJobRelaunch`.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Estats i tipus](statuses.html) | Tots els estats que pot tenir una tasca, i els tipus de tasca |
| [Seguir una tasca](following.html) | Sortida en directe, extravars, filtres i baixades |
| [Accions sobre les tasques](actions.html) | Llançar, avortar, rellançar, aprovar o rebutjar, i suprimir una tasca |
| [Posar tasques en pausa](pausing.html) | Aturar una tasca en execució entre dos passos, i deixar que continuï més tard |
| [Programacions](schedules.html) | Executar un formulari més tard, segons un cron o una rrule, i gestionar totes les programacions |
| [Tasques desades](stored-jobs.html) | Guardar les dades d'un formulari per tornar-les a carregar més tard |
| [Neteja](cleanup.html) | Tasques interrompudes per un reinici, i quant de temps es conserven les tasques acabades |
| [Processos del sistema](system-tasks.html) | Els processos de manteniment que AnsibleForms executa sol, i quan s'executen |
