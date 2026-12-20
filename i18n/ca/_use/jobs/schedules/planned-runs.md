---
layout: default
title: "Execucions planificades"
parent: "Programacions"
nav_order: 5
translated_from: 0024423cf160796d590e61f88e396ad3f231f69b
---

# Execucions planificades
{: .no_toc }

Què fa Executa més tard: una execució d'un formulari, com a l'usuari que l'ha planificada
{: .fs-6 .fw-300 }

---

Per a administradors: les execucions que els usuaris planifiquen per a ells mateixos, i com es comproven.

**Executa més tard (una vegada)** crea una execució planificada: una programació única lligada a l'usuari que l'ha triada. Des de la 7.2.0 això val per a tots els usuaris, també per a un admin o per a un amb `allowScheduledJobs`.

- **Quan es planifica**, el servidor comprova que l'usuari pugui executar el formulari (els seus `roles`), i el mode detallat necessita `allowVerboseMode`. Una execució planificada és sempre única; una expressió cron o una rrule es rebutja. A partir de la 7.13.0, el [mode check](../actions.html#check-mode) necessita `allowCheckMode`.
- **Amb la validació del llançament a `enforce`**, els valors dels camps es comproven en planificar-la, de manera que una execució que es rebutjaria es rebutja mentre l'usuari encara hi és al davant.
- **Quan s'executa**, la tasca s'executa com a aquest usuari, i és seva, amb les mateixes comprovacions que un llançament des del navegador: els rols del formulari tal com són en aquell moment, les extravars reservades eliminades i la validació del llançament. `ansibleforms_user` el descriu.

Qui la planifica sense tenir `allowScheduledJobs` no veu **Tasques > Programats**; la tasca apareix al seu propi historial de tasques. Una execució planificada sempre se suprimeix després de la seva execució.
