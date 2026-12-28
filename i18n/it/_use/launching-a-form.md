---
layout: default
title: "Avviare un modulo"
nav_order: 1
translated_from: 0e95028adc716756c6a7ec511ea412b657e9313e
---

# Avviare un modulo
{: .no_toc }

Trovare un modulo, compilarlo, e avviarne il job subito o più tardi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per chiunque usi i moduli: dalla pagina dei moduli a un job in esecuzione.

---

## Trovare il modulo

**Moduli**, nell'intestazione, mostra ogni modulo che puoi eseguire. Ciò che vedi dipende dai tuoi [ruoli](profile/permissions.html), quindi un collega può vedere altri moduli.

![La pagina dei moduli](assets/screenshots/dashboard.jpg)

- **Categorie**: il menu a sinistra raggruppa i moduli; **Tutti i moduli** li mostra tutti.
- **Cerca**: la casella sopra i moduli li filtra per nome.
- **Preferiti**: dalla 7.11.0 la stella su un modulo, o **Preferito** nella sua pagina, lo aggiunge ai tuoi preferiti, e **Preferiti** mostra allora solo quelli. Ti seguono in ogni browser.
- **Riquadri** o **Elenco**: cambia il modo in cui vengono mostrati i moduli.

Se un modulo che ti aspettavi non compare, di solito è una questione di ruoli: vedi [Un modulo manca dalla dashboard](troubleshooting.html#a-form-is-missing-from-the-dashboard).

---

## Compilarlo

Apri il modulo e compila i suoi campi. Un campo può dipendere da un altro: una lista può riempirsi dopo che scegli un valore più in alto, e un campo può comparire o sparire man mano che procedi.

![Un modulo](assets/screenshots/form.jpg)

- I **campi obbligatori** devono avere un valore, e un valore che viola una regola viene segnalato con il motivo.
- **Pagine**: un [wizard](forms/wizard.html) chiede i suoi campi un passo alla volta.
- **Cerca**, sopra i campi, evidenzia i campi il cui nome contiene il testo che digiti; **Invio** va al successivo.
- **Carica da archivio**, sopra i campi quando il tuo ruolo lo prevede, compila il modulo con valori che hai [salvato](jobs/stored-jobs.html) prima.
- **Cronologia** mostra quanto dura di solito il modulo, quanto spesso riesce e le sue ultime esecuzioni, dalla 7.14.0 (vedi [Cronologia del modulo](jobs/actions.html#form-history)).
- **Variabili extra**, quando il tuo ruolo lo prevede, mostra in anteprima ciò che riceverà il job.
- **Un link con valori**: `/form/<name>?field=value` apre il modulo con quel campo compilato, al posto del suo valore predefinito. Uniscine diversi con `&`, e ripeti un campo che accetta più valori: `?env=dev&env=test`.
- **Il pannello degli avvisi**: un triangolo arancione sopra i campi mostra che il modulo ha un problema, come una query che fallisce o un riferimento a un campo sconosciuto; fai clic per leggerli.
- **I pulsanti di debug**, con l'[opzione di ruolo](repositories/role-options.html) `showDebugButtons`: la lente d'ingrandimento sopra i campi mostra i campi nascosti, quella accanto a un campo la sua espressione, e l'occhio il suo valore grezzo.

---

## Avviarlo

**Invia** avvia il job. La freccia accanto contiene le altre scelte, ognuna mostrata quando il tuo ruolo la consente:

| Scelta | Cosa succede |
|---|---|
| **Invia** | Il job parte subito |
| **Esegui più tardi (una volta)** | Il job gira una volta, alla data e all'ora che scegli |
| **Pianifica (ricorrente)** | Il modulo gira ripetutamente, secondo una pianificazione |
| **Salva** | Nulla viene eseguito: i valori vengono conservati, per caricarli di nuovo in seguito |

La seconda e la terza sono descritte in [Pianificazioni](jobs/schedules.html), l'ultima in [Job salvati](jobs/stored-jobs.html).

---

## Dopo l'avvio

L'output del job compare sotto il modulo e segue il job finché non termina. Puoi lasciare la pagina: il job prosegue, e lo ritrovi in **Job**.

- **Attende un'approvazione**: prima qualcuno deve dare il consenso, vedi [Approvazioni](profile/approvals.html).
- **È in esecuzione**: segui il suo output, o fermalo con **Interrompi**, vedi [Seguire un job](jobs/following.html).
- **È terminato**: **Chiudi output** torna al modulo con i suoi valori. Dalla 7.10.0 la freccia accanto allo stato ha un menu per pianificare quei valori, eseguirli più tardi o salvarli.
- **È fallito**: leggi l'output, poi [rilancialo](jobs/actions.html#relaunch-a-job) quando il tuo ruolo lo consente.

Cosa controlla il server a un avvio, e gli altri modi di avviare un job, sono descritti in [Avviare un job](jobs/actions.html#launch-a-job).
