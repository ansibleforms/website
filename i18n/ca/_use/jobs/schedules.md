---
layout: default
title: "Programacions"
nav_order: 3
has_children: true
has_toc: false
redirect_from:
  - /schedules.html
  - /schedules/
  - /schedules/scheduling.html
  - /schedules/schedules-page.html
translated_from: 4776cba75043f92640e942cd03a6c5bb740f68e8
---

# Programacions
{: .no_toc }

Executa un formulari més tard, segons un cron o una rrule, i gestiona totes les programacions
{: .fs-6 .fw-300 }

---

Per a tothom que vol que un formulari s'executi sense ser-hi present: què és una programació, i qui en pot crear una.

---

## Què és una programació

Una programació executa un formulari sola, amb els valors amb què es va crear: una vegada a una hora determinada, o de manera repetida. Cada execució és una [tasca](./) normal, amb el seu propi estat i la seva pròpia sortida.

En crees una des d'un formulari, amb la fletxa del costat d'**Envia**, o a **Tasques > Programats**. El que pots fer depèn de les teves [opcions de rol](../repositories/role-options.html):

| Opció de rol | Què permet |
|---|---|
| `allowPlannedJobs` | **Executa més tard**: planificar una execució d'un formulari per a tu mateix, una vegada |
| `allowScheduledJobs` | Crear, veure i canviar totes les programacions, úniques i recurrents: una opció de nivell d'administrador (vegeu [l'advertiment](schedules/creating.html#the-form-actions)) |

---

## En aquesta secció

Cada tema té la seva pròpia pàgina:

| Pàgina | Què tracta |
|---|---|
| [Programar un formulari](schedules/creating.html) | Executar un formulari més tard, o de manera repetida, des del formulari mateix |
| [La pàgina de programacions](schedules/list.html) | Totes les programacions en una llista, i la pàgina de cadascuna |
| [Horari i final](schedules/timing.html) | Amb un cron, amb una regla de recurrència o una vegada, i quan s'atura |
| [Com s'executa una programació](schedules/running.html) | La cua, l'usuari amb què s'executa, i la tasca que crea |
| [Execucions planificades](schedules/planned-runs.html) | Què fa Executa més tard: una execució d'un formulari, com a l'usuari que l'ha planificada |
| [A git i a l'API](schedules/as-code.html) | Programacions guardades en un repositori git, i els seus camps a l'API |
