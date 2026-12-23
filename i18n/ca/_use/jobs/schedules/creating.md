---
layout: default
title: "Programar un formulari"
parent: "Programacions"
nav_order: 1
translated_from: 9bcc75b45fdf48ed138597a7dd40d8cf659292f9
---

# Programar un formulari
{: .no_toc }

Executar un formulari més tard, o de manera repetida, des del formulari mateix
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tothom el rol del qual ho permeti: les accions del costat d'**Envia**, i què demana cadascuna.

---

## Les accions del formulari

Un formulari pot fer més que executar-se immediatament: el desplegable que hi ha al costat del seu botó **Envia** conté tres accions més.

| Acció | Què fa | Opció de rol |
|---|---|---|
| **Programa (recurrent)** | Crea una programació que executa el formulari segons una expressió cron | `allowScheduledJobs` |
| **Executa més tard (una vegada)** | Crea una programació que executa el formulari una vegada, a la data i l'hora que triïs | `allowPlannedJobs` |
| **Desa** | Desa els valors dels camps, per tornar-los a carregar al formulari més tard | `allowStoredJobs` |

Una acció l'opció de rol de la qual està desactivada no es mostra. El formulari es valida abans de qualsevol d'elles, igual que per a **Envia**. Totes dues accions de programació creen una entrada a **Tasques > Programats**; **Desa** crea una entrada a la pàgina **Tasques desades**. La barra lateral de la pàgina [Tasques](../) les obre a **Futur**, com a **Programats** i **Desats**. Les opcions de rol es descriuen a [Opcions de rol](../../repositories/role-options.html).

{: .warning }
> Tracta `allowScheduledJobs` com una opció de nivell d'administrador. Les seves programacions no pertanyen a l'usuari que les ha creat: tots els usuaris amb l'opció veuen i poden canviar totes les programacions. A més, una programació d'aquestes s'executa amb drets d'administrador, per a qualsevol formulari, sigui quin sigui l'accés propi de qui l'ha creada. Concedeix-la només a rols en què confiaries com a administradors.

{: .note }
> **Executa més tard (una vegada)** només necessita `allowPlannedJobs`. Planifica una execució **com a l'usuari que la tria**, també si és un admin: el servidor comprova que l'usuari pugui executar el formulari, i la tasca s'executa com a ell, i és seva, quan arriba l'hora (vegeu [Execucions planificades](planned-runs.html)).

---

## Programar un formulari

Omple el formulari, obre el desplegable que hi ha al costat d'**Envia** i tria una de les accions de programació.

- **Programa (recurrent)** obre **Crea una programació**: introdueix un **Nom** i una **Expressió cron** (la per defecte, `0 0 * * *`, s'executa cada dia a mitjanit), i després selecciona **Crea una programació**.
- **Executa més tard (una vegada)** obre **Executa més tard**: introdueix un **Nom** i tria la data i l'hora a **Executa el**, i després selecciona **Programa la tasca**.

El nom ha de ser únic entre totes les programacions. La programació conserva el nom del formulari i una còpia de les extravars que ha produït el formulari en aquell moment, escrites en YAML; cada execució fa servir aquesta còpia, així que edita-la a la pàgina de la programació per canviar el que rep la tasca. Per temporitzar-la amb una rrule, o donar-li un final, obre la seva pàgina i canvia la seva pestanya **Programació**.

![Programacions](../../assets/screenshots/schedules.jpg)
