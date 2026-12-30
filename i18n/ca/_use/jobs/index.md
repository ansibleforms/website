---
layout: default
title: "Tasques"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /jobs.html
permalink: /jobs/
translated_from: e32a5b8169c2c8fbca4c030cfb70dbe5c54a234a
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
* el seu [**tipus de tasca**](types.html) i el seu [**estat**](statuses.html), i la seva **hora d'inici** i **hora de finalització**;
* la seva **sortida**, les extravars i les credencials amb què s'ha executat, i els valors dels camps introduïts al formulari.

Un formulari multipas crea una tasca per al formulari i una tasca per a cada pas. Els passos estan enllaçats a la tasca principal i es mostren a sota.

Les mateixes tasques es poden llançar, seguir i gestionar a través de l'[API REST](../api/jobs.html).

---

## La pàgina Tasques

L'enllaç **Tasques** de la capçalera obre la llista de totes les tasques, de la més recent a la més antiga (`/jobs/all`). La pàgina i el seu enllaç es mostren als usuaris el rol dels quals defineix l'[opció de rol](../repositories/role-options.html) `showJobs`.

![La llista de tasques](../assets/screenshots/job-log.jpg)

El menú de l'esquerra ordena les tasques en el temps, amb el nombre de tasques de cada entrada; una entrada d'estat filtra la llista per aquest estat:

| Secció | Entrada del menú | Mostra |
|---|---|---|
| **Passat** | **Correctes** | Tasques amb l'estat `success` |
|  | **Cal atenció** | Tasques amb l'estat `warning`, des de la 7.8.0 (vegeu [Una tasca que requereix atenció](statuses.html#a-job-that-needs-attention)) |
| | **Fallides** | Tasques amb l'estat `failed` |
| | **Avortades** | Tasques amb l'estat `aborted` |
| | **Rebutjat** | Tasques amb l'estat `rejected` |
| | **Abandonat** | Tasques amb l'estat `abandoned` |
| **Present** | **En execució** | Tasques amb l'estat `running` |
| | **En pausa** | Tasques amb l'estat `paused`, a partir de la 7.10.0 (vegeu [Posar tasques en pausa](pausing.html)) |
|  | **Esperant aprovació** | Tasques amb l'estat `approve` |
| **Futur** | **Programats** | La pàgina [Programacions](schedules.html) (opció de rol `allowScheduledJobs`) |
| | **Desats** | La pàgina [Tasques desades](stored-jobs.html) (opció de rol `allowStoredJobs`) |
| | **Sistema** | La pàgina [Processos del sistema](system-tasks.html), des de la 7.8.0 (opció de rol `showSettings`, administradors) |

El recompte d'una entrada de **Present** es torna taronja mentre té alguna tasca. El menú no té cap entrada per a totes les tasques: l'enllaç **Tasques** de la capçalera les mostra totes.

A sobre de la taula, a la línia del títol:

* el **quadre de cerca** conserva les tasques les columnes visibles de les quals contenen el text (sense distingir majúscules i minúscules), o un dels passos de les quals el té com a id o destinació;
* **Selecciona'ls tots** marca totes les tasques de la llista que pots suprimir, i les que estan en pausa i pots reprendre o avortar, a totes les pàgines, amb la cerca i els filtres aplicats, i **Esborra la selecció** les desmarca;
* **Suprimeix** (amb el nombre de tasques marcades) suprimeix juntes les tasques marcades a la primera columna;
* **Reprèn** i **Avorta**, des de la 7.10.0, actuen sobre les tasques en pausa d'entre les marcades;
* **Columnes** mostra o amaga les columnes **ID**, **Formulari**, **Tipus de tasca**, **Hora d'inici**, **Hora de finalització**, **Durada**, **Estat** i **Llançat per**; la durada d'una tasca en execució va augmentant;
* **Actualitza** torna a carregar la llista.

Des de la 7.14.0 la llista té totes les tasques conservades, llegides del servidor una pàgina cada vegada: la cerca, els filtres i l'ordre les cobreixen totes, no només la pàgina que es mostra. El menú compta totes les tasques que pots veure, sigui què sigui el que es cerca o es filtra. Fins a la 7.13 la llista, la cerca i els recomptes del menú només cobrien les tasques més recents, `1000` tret que `JOBS_LIST_SIZE` digués una altra cosa.

Un clic a la capçalera d'una columna ordena la llista per aquella columna. Des de la 7.14.0 obre en lloc d'això un menú sota la capçalera, que ordena la llista en els dos sentits i la filtra per aquella columna:

* **text**: un quadre de cerca i una casella per a cada valor que deixen la cerca i els altres filtres, amb **Selecciona-ho tot**;
* **nombres**: des de i fins a, una durada en minuts;
* **dates**: des de i fins a, cadascuna triada en un calendari.

Un embut blau a la capçalera assenyala una columna filtrada, i **Treu el filtre** al seu menú treu el filtre. Els filtres de diverses columnes se sumen. Les llistes de la configuració i de les pàgines de registre tenen els mateixos menús, i també el [registre d'auditoria](../observability/audit-log.html).

Una tasca multipas té una fletxa just abans del seu formulari que en desplega els passos; un clic a la resta d'una fila obre la tasca, o la seva revisió quan espera la teva aprovació.

---

## La campana

La campana de la capçalera, i el que compta, es descriu a [A l'aplicació](../notifications/in-the-app.html#the-bell).

---

## Qui veu quines tasques

Les tasques que veu un usuari depenen dels seus rols:

| Usuari | Veu |
|---|---|
| Administrador (rol `admin`) | Totes les tasques |
| Opció de rol `showAllJobLogs` | Totes les tasques |
| Opció de rol `manageAllJobs` (a partir de la 7.3.0) | Totes les tasques, i les pot avortar, suprimir i rellançar; des de la 7.14.0 no pot avortar la d'un formulari amb `abortable: false` |
| Qualsevol altre usuari | Les seves pròpies tasques, i les tasques que esperen una aprovació que poden donar: pel seu rol i, des de la 7.12.0, per grup, per usuari o com a [delegat](../profile/approvals/delegating.html) |

Fins a la 7.2, qualsevol usuari podia obrir qualsevol tasca pendent d'aprovació, incloses les seves extravars i la seva sortida; a partir de la 7.3.0 només ho poden fer el seu propietari i els seus aprovadors. Veure una tasca no dona dret a totes les accions sobre ella: avortar, suprimir i rellançar la tasca d'un altre usuari requereix ser administrador o tenir `manageAllJobs`, i `showAllJobLogs` només mostra les tasques. Des de la 7.14.0 només un admin avorta les tasques d'un formulari amb `abortable: false`. Per suprimir també cal `allowJobDeletion`, i per rellançar, `allowJobRelaunch`.

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Estats de les tasques](statuses.html) | Tots els estats que pot tenir una tasca, i què pots fer amb una tasca en cadascun |
| [Tipus de tasca](types.html) | Les classes de tasca, i què executa cadascuna |
| [Seguir una tasca](following.html) | Sortida en directe, extravars, filtres i baixades |
| [Accions sobre les tasques](actions.html) | Llançar, avortar, rellançar, aprovar o rebutjar, i suprimir una tasca |
| [Posar tasques en pausa](pausing.html) | Aturar una tasca en execució entre dos passos, i deixar que continuï més tard |

Pàgines relacionades:

| Pàgina | Què tracta |
|---|---|
| [Programacions](schedules.html) | Executar un formulari més tard, segons un cron o una rrule, i gestionar totes les programacions |
| [Tasques desades](stored-jobs.html) | Guardar les dades d'un formulari per tornar-les a carregar més tard |
| [Neteja](cleanup.html) | Tasques interrompudes per un reinici, i quant de temps es conserven les tasques acabades |
| [Processos del sistema](system-tasks.html) | Els processos de manteniment que AnsibleForms executa sol, i quan s'executen |
