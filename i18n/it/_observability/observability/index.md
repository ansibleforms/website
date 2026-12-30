---
layout: default
title: "Le pagine di osservabilità"
nav_order: 1
permalink: /observability/
translated_from: eea2e8ee9aba597fa62296ae42c457a1bff4158c
---

# Le pagine di osservabilità
{: .no_toc }

Come sta l'istanza in questo momento, e cosa vi è successo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le pagine

Dalla 7.13.0 **Osservabilità** nell'intestazione apre le pagine che mostrano come sta l'istanza e cosa vi è successo. Lì non si configura nulla: quello resta in **Impostazioni**. Dalla 7.14.0 sono in cinque gruppi:

| Gruppo | Pagina | Cosa mostra |
|---|---|---|
| **Panoramica** | [**Riepilogo**](summary.html) | Cosa richiede attenzione, i job di un periodo e il sistema a colpo d'occhio |
| | [**Job**](jobs.html) | I job pianificati, in esecuzione e in attesa ora, e quelli terminati in un periodo |
| | [**Topologia**](topology.html) | I nodi controller, i runner e i builder, e come è connesso ciascuno |
| | [**Stato**](status.html) | Lo stato di salute dell'istanza e dei sistemi da cui dipende |
| **Analisi** | [**Esecuzioni dei moduli**](insights.html#form-runs) | Quanto spesso viene eseguito ogni modulo, quante esecuzioni riescono e quanto durano |
| | [**Modifiche agli host**](insights.html#host-changes) | Cosa hanno cambiato i job su ogni host |
| | [**Errori degli host**](insights.html#host-failures) | Cosa è fallito su ogni host, e perché |
| | [**Approvazioni**](insights.html#approvals) | Come è finita ogni approvazione, chi l'ha decisa e quanto ha atteso il suo job |
| **Risorse** | [**Calcolo**](resources.html#compute) | La CPU usata dal server |
| | [**Memoria**](resources.html#memory) | La memoria usata dal server |
| | [**Rete**](resources.html#network) | Le richieste HTTP che il server riceve e fa |
| | [**Archiviazione**](resources.html#storage) | Lo spazio su disco, e la dimensione di ogni cartella persistente |
| **Connessioni** | [**Repository**](connections.html#repositories) | I pull e i push, e perché alcuni sono falliti |
| | [**Runner**](connections.html#runners) | Se i runner tengono il passo con i job |
| | [**Builder**](connections.html#builders) | Lo stesso per i builder |
| | [**Notifiche**](connections.html#notifications) | Le notifiche inviate, quelle non inviate, e perché |
| **Log** | [**Registro di audit**](audit-log.html) | Chi ha cambiato cosa, e se era consentito |
| | [**Log del server**](../production/logs.html#the-server-log-page) | Il log del server stesso, per la risoluzione dei problemi |

Nella 7.13 c'erano **Riepilogo**, **Topologia**, **Risorse** (una sola pagina), **Stato** e i due log. Prima della 7.13.0 **Stato**, **Registro di audit** e **Log del server** erano in **Impostazioni**.

---

## Chi le vede

Ogni pagina richiede un'[opzione di ruolo](../repositories/role-options.html):

| Opzione di ruolo | Cosa apre |
|---|---|
| `showObservability` | Ogni pagina tranne i due log |
| `showAuditLog` | **Registro di audit** |
| `showLogs` | **Log del server** |

`showSettings` le apre tutte tranne **Log del server**, che richiede sempre `showLogs`. Un utente che non può vedere i job di tutti gli utenti (`showAllJobLogs`) vede solo i propri job, e quelli in attesa di un'approvazione che può dare, in **Riepilogo**, **Job**, le pagine di Analisi e **Notifiche**.

---

## Il periodo

Dalla 7.14.0 un menu a discesa accanto al titolo sceglie i giorni che una pagina mostra. **Topologia** e **Stato** non ne hanno uno, perché mostrano come stanno le cose ora:

| Scelta | Cosa comprende |
|---|---|
| **Oggi** | Da mezzanotte; una pagina si apre su questa scelta |
| **Questa settimana**, **Settimana scorsa** | Una settimana comincia di lunedì |
| **Questo mese**, **Mese scorso** | Un mese di calendario |
| **Ultimi 90 giorni** | Ogni giorno conservato, quindi il numero segue per quanto tempo si conservano i dati di quella pagina, 365 giorni al massimo |

I giorni sono quelli del fuso orario nelle tue [preferenze](../profile/preferences.html). Solo **Log del server** li conta nel fuso orario del log, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

---

## Schede, grafico e tabella

Le pagine con un periodo si leggono allo stesso modo, tranne **Riepilogo** e **Job**, che hanno una disposizione propria:

* **Le schede** contengono i numeri del periodo, confrontati con il periodo precedente. Un periodo non ancora finito si confronta con la stessa parte di quello precedente, quindi questa settimana fino a ora con la settimana scorsa fino allo stesso momento. Un trattino significa che il periodo precedente non è conservato per intero.
* **Il grafico** ha una barra per ogni giorno, o per ogni ora quando il periodo è un solo giorno. Un clic su una barra restringe a essa le schede e la tabella. In **Calcolo**, **Memoria**, **Rete**, **Runner** e **Builder**, un clic su un giorno ne mostra anche le ore, e **Tutti i giorni** torna indietro.
* Si può fare clic anche su **una riga** delle pagine di Analisi, di **Repository** e di **Notifiche**: le schede e il grafico mostrano allora solo quella riga.
* Un secondo clic sulla stessa barra o riga, un clic accanto o Esc mostra di nuovo l'intero periodo.
* **La ricerca** guarda in ogni colonna, e un clic sull'intestazione di una colonna apre il suo [menu](../jobs/#the-jobs-page), per ordinare e filtrare.
* **Colonne** nasconde e mostra le colonne, ed **Esporta CSV** salva le righe che la ricerca e i filtri mantengono.

Le pagine di Analisi e **Notifiche** leggono al massimo le ultime 1000 righe del periodo, e lo dicono quando ce ne sono di più: scegli un periodo più breve per le altre. **Esecuzioni dei moduli** non ha questo limite.

---

## Per quanto tempo si conservano i dati

Ciò che le pagine mostrano viene da posti diversi, ognuno con il proprio limite di età:

| Pagine | Conservati per |
|---|---|
| **Riepilogo**, **Job**, **Esecuzioni dei moduli**, **Modifiche agli host**, **Errori degli host** | Quanto i job: [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS), 90 giorni per impostazione predefinita |
| **Approvazioni**, le pagine di Risorse, le pagine di Connessioni | 90 giorni, registrati dalla 7.14.0 in poi |
| **Registro di audit** | [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS), 365 giorni per impostazione predefinita |
| **Log del server** | [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS), 90 giorni per impostazione predefinita |

---

## Disattivarle

Dalla 7.14.0 l'interruttore **Osservabilità** in **Impostazioni > Aspetto > Collegamenti** ([`SHOW_OBSERVABILITY`](../customization/features.html#env_SHOW_OBSERVABILITY), attivo per impostazione predefinita) nasconde le pagine a tutti, admin compresi. Si applica senza riavvio.

I due log restano per chi può leggerli, e il collegamento nell'intestazione si chiama allora **Log**. Finché è disattivato, non viene aggiunto nulla alla cronologia delle approvazioni, delle risorse e delle connessioni. Ciò che era stato registrato prima sparisce comunque dopo 90 giorni.

---

## Per altri strumenti

Un sistema di monitoraggio, uno strumento di tracciamento o un SIEM riceve i suoi dati senza queste pagine:

| Pagina | Cosa mostra |
|---|---|
| [Monitoraggio](../production/monitoring.html) | Probe di salute e metriche Prometheus |
| [Tracciamento](../production/tracing.html) | Una traccia OpenTelemetry di ogni job |
| [Syslog](../production/logs.html#syslog) | Il log del server e le voci di audit, inviati man mano che vengono scritti |
