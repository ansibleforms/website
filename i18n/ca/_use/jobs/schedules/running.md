---
layout: default
title: "Com s'executa una programació"
parent: "Programacions"
nav_order: 4
translated_from: ba47f3a87d4374ba1c98c6374398200b52b61c19
---

# Com s'executa una programació
{: .no_toc }

La cua, l'usuari amb què s'executa, i la tasca que crea
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a administradors i autors de playbooks: què passa quan arriba l'hora d'una programació.

---

## Quan arriba l'hora
{: #how-a-schedule-runs }

Quan arriba l'hora d'una programació, es posa a la cua, i el servidor inicia les programacions de la cua d'una en una, comprovant la cua cada 10 segons.

- Les programacions **recurrents** se salten una execució mentre l'anterior encara és a la cua o s'està llançant. La tasca mateixa no s'espera: una tasca que triga més que el temps entre dues execucions se solapa amb la següent.
- Les programacions **úniques** s'executen durant el minut següent al seu moment, i després se suprimeixen (o es conserven, desactivades, quan **Eliminar després d'executar-se** està desactivat), també quan s'inicien amb **Executa ara**.
- L'**Estat** és `success` quan s'ha iniciat la tasca i `failed` quan no s'ha pogut iniciar. Un `success` només diu que la tasca s'ha llançat: obre la tasca per veure com ha acabat.

Una programació creada amb `allowScheduledJobs` s'executa com l'usuari integrat `Schedule Service` (tipus `schedule`) amb el rol `admin`. Pot executar qualsevol formulari, sigui quin sigui l'accés de la persona que ha creat la programació, i `ansibleforms_user` a les seves extravars descriu aquest usuari. Una [execució planificada](planned-runs.html), en canvi, s'executa com l'usuari que l'ha planificada.

La tasca també rep un objecte `schedule`, de manera que un playbook sap que l'ha iniciat una programació:

```yaml
schedule:
  id: 3
  name: Nightly cleanup
  description: ''
  form: Cleanup servers
  one_time_run: null
```

El seu `one_time_run` és el moment de l'execució d'una programació d'una sola vegada, `null` per a una de recurrent. També porta la resta de la configuració de la programació, com ara `enabled` i `repository`, i `run_at`: el mateix moment amb el seu nom d'abans de la 7.8.0 (obsolet, s'elimina a la 8).

---

## Quan el formulari canvia

Una programació fa referència al seu formulari pel nom i l'executa tal com està definit en el moment de cada execució.

- **El formulari s'edita**: la següent execució fa servir la nova definició (playbook, plantilla, inventari) amb les extravars desades a la programació. El formulari no es renderitza, així que no es recalcula cap camp; edita les extra vars de la programació perquè hi coincideixin.
- **El formulari es reanomena o s'elimina**: l'execució falla, l'**Estat** passa a `failed` i l'**Últim llançament**, quan s'hi passa el ratolí per sobre, diu `Failed to launch: No such form '<name>'`. Edita la programació i tria el formulari correcte, o suprimeix-la.

---

## Tasques programades a l'historial de tasques

Cada execució d'una programació crea una tasca normal, que apareix a la pàgina [Tasques](../) amb `Schedule Service` com a usuari o, per a una execució planificada, amb l'usuari que l'ha planificada. Una tasca de `Schedule Service` no pertany a la persona que ha creat la programació, de manera que només la veuen els administradors i els usuaris amb `showAllJobLogs`; la tasca d'una execució planificada també la veu el seu usuari. La pestanya **Execucions** de la programació mostra les tasques que ha iniciat, i la seva **Tasca iniciada** enllaça a l'última.
