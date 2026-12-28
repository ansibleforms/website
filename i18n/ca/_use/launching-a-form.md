---
layout: default
title: "Llançar un formulari"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Llançar un formulari
{: .no_toc }

Troba un formulari, omple'l, i inicia'n la tasca ara o més tard
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per a tothom que fa servir formularis: de la pàgina de formularis a una tasca en execució.

---

## Troba el formulari

**Formularis**, a la capçalera, mostra tots els formularis que pots executar. El que veus depèn dels teus [rols](profile/permissions.html), així que un company pot veure altres formularis.

![La pàgina de formularis](assets/screenshots/dashboard.jpg)

- **Categories**: el menú de l'esquerra agrupa els formularis; **Tots els formularis** els mostra tots.
- **Cerca**: el quadre de sobre dels formularis els filtra pel nom.
- **Preferits**: des de la 7.11.0 l'estrella d'un formulari, o **Preferit** a la seva pàgina, l'afegeix als teus preferits, i **Preferits** només mostra llavors aquests. Et segueixen a tots els navegadors.
- **Mosaic** o **Llista**: canvia com es mostren els formularis.

Un formulari que esperaves i no veus és gairebé sempre una qüestió de rols: vegeu [Falta un formulari al tauler](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Omple'l

Obre el formulari i omple'n els camps. Un camp pot dependre d'un altre: una llista es pot omplir sola després que triïs un valor més amunt, i un camp pot aparèixer o desaparèixer a mesura que avances.

![Un formulari](assets/screenshots/form.jpg)

- Els **camps obligatoris** han de tenir un valor, i un valor que incompleix una regla es marca amb el motiu.
- **Pàgines**: un [assistent](forms/wizard.html) demana els seus camps pas a pas.
- **Cerca**, a sobre dels camps, ressalta els camps el nom dels quals conté el text que escrius; **Retorn** va al següent.
- **Carrega des de les desades**, a sobre dels camps quan el teu rol ho té, omple el formulari amb valors que has [desat](jobs/stored-jobs.html) abans.
- **Historial** mostra quant sol trigar el formulari, amb quina freqüència acaba amb èxit i les seves últimes execucions, des de la 7.14.0 (vegeu [Historial del formulari](jobs/actions.html#form-history)).
- **Extravars**, quan el teu rol ho té, previsualitza el que rebrà la tasca.
- **Un enllaç amb valors**: `/form/<name>?field=value` obre el formulari amb aquell camp omplert, en lloc del seu valor per defecte. Uneix-ne diversos amb `&`, i repeteix un camp que accepta diversos valors: `?env=dev&env=test`.
- **El panell d'avisos**: un triangle taronja a sobre dels camps indica que el formulari té un problema, com ara una consulta que falla o una referència a un camp desconegut; fes-hi clic per llegir els avisos.
- **Els botons de depuració**, amb l'[opció de rol](repositories/role-options.html) `showDebugButtons`: la lupa de sobre dels camps mostra els camps ocults, la del costat d'un camp la seva expressió, i l'ull el seu valor en brut.

---

## Llança'l

**Envia** inicia la tasca. La fletxa del costat conté les altres opcions, cadascuna visible quan el teu rol ho permet:

| Tria | Què passa |
|---|---|
| **Envia** | La tasca comença ara |
| **Executa més tard (una vegada)** | La tasca s'executa una vegada, a la data i l'hora que triïs |
| **Programa (recurrent)** | El formulari s'executa de manera repetida, segons una programació |
| **Desa** | No s'executa res: els valors es guarden, per tornar-los a carregar més endavant |

La segona i la tercera es descriuen a [Programacions](jobs/schedules.html), l'última a [Tasques desades](jobs/stored-jobs.html).

---

## Després del llançament

La sortida de la tasca apareix sota el formulari i segueix la tasca fins que acaba. Pots sortir de la pàgina: la tasca continua, i la tornes a trobar a **Tasques**.

- **Espera una aprovació**: abans algú hi ha d'estar d'acord, vegeu [Aprovacions](profile/approvals.html).
- **S'executa**: segueix-ne la sortida, o atura-la amb **Avorta**, vegeu [Seguir una tasca](jobs/following.html).
- **Ha acabat**: **Tanca la sortida** torna al formulari amb els seus valors. Des de la 7.10.0 la fletxa del costat de l'estat té un menú per programar aquests valors, executar-los més tard o desar-los.
- **Ha fallat**: llegeix la sortida, i després [rellança-la](jobs/actions.html#relaunch-a-job) quan el teu rol ho permeti.

El que comprova el servidor en un llançament, i les altres maneres d'iniciar una tasca, es descriuen a [Llançar una tasca](jobs/actions.html#launch-a-job).
