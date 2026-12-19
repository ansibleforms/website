---
layout: default
title: Nell'app
nav_order: 5
translated_from: 45f90308998e24f9f01e592208e67ae5d65511d7
---

# Nell'app
{: .no_toc }

La campanella nell'intestazione e le notifiche del tuo desktop
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La campanella

Dalla 7.12.0 la campanella nell'intestazione raccoglie ciò che ti aspetta, con un contatore rosso del totale.

Un clic apre sempre il suo menu, che elenca solo le righe in cui qualcosa è in attesa, ognuna con un contatore arancione, in quest'ordine:

| Riga | Conta | Mostrata a | Un clic apre |
|---|---|---|---|
| **Job in pausa** | I job in pausa che vedi sotto **In pausa**: tutti per un amministratore o un ruolo con `showAllJobLogs` o `manageAllJobs`, altrimenti i tuoi. Un job multistep conta una volta, non i suoi passi | Gli utenti che vedono la pagina Job | **Job > In pausa** |
| **Job in attesa di approvazione** | I job in attesa di un'approvazione che uno dei tuoi ruoli può dare, tutti per un amministratore | Gli utenti che vedono la pagina Job | **Job > In attesa di approvazione** |
| **Runner in attesa di approvazione** | I [runner che hanno chiesto di unirsi](../runners/list.html#approving-a-runner) | I ruoli con `showSettings` o `showConnectionsSettings` | **Connessioni > Runner** |
| **Builder in attesa di approvazione** | I [builder che hanno chiesto di unirsi](../rte/builder.html#joining-the-controller) | Gli stessi | **Connessioni > Builder** |
| **Repository con pull non riuscito** | I [repository](../repositories/adding.html#the-repositories-page) il cui ultimo pull non è riuscito | Gli stessi | **Connessioni > Repository** |
| **Repository con push non riuscito** | I repository il cui ultimo push non è riuscito | Gli stessi | **Connessioni > Repository** |

Una riga lascia il menu da sola appena la sua causa è risolta: il job ripreso o interrotto, il job, il runner o il builder approvato o rifiutato, il pull o il push successivo riuscito. I contatori si aggiornano in tempo reale, senza ricaricare.

Quando nulla è in attesa, la campanella non mostra alcun contatore e il suo menu mostra un'unica riga grigia con una spunta, **Niente in sospeso**.

Fino alla 7.11 la campanella contava solo i job e i runner in attesa di approvazione, e apriva il loro elenco quando ne attendeva un solo tipo.

---

## Notifiche desktop

Le notifiche desktop si attivano in **Profilo > Preferenze**.

Dalla 7.3.0 la scheda **Notifiche** attiva le notifiche desktop in questo browser, per gli utenti il cui ruolo imposta `showJobs`.

Il browser chiede il permesso la prima volta. Quando blocca le notifiche per il sito, l'interruttore resta disattivato e spiega come consentirle, e un sito in semplice `http` non può mostrarle affatto. Una volta attive, arriva una notifica:

| Quando | Cosa dice | Un clic su di essa |
|---|---|---|
| Un job che hai avviato termina | Il modulo e il suo esito, come *Patch Linux servers: Riuscito*, con il numero del job e la durata | Porta in primo piano la scheda su quel job |
| Un job attende la tua approvazione | Il modulo, il numero del job e chi l'ha avviato, con i pulsanti **Approva** e **Rifiuta** | Apre i job in attesa di approvazione |

I pulsanti **Approva** e **Rifiuta** compaiono in Chrome ed Edge; Firefox e Safari mostrano la notifica senza di essi, e lo stesso fa un sito con un certificato autofirmato, perché i pulsanti richiedono un service worker. Le notifiche arrivano solo mentre è aperta una scheda di AnsibleForms, anche in background: non viene inviato nulla una volta chiuse tutte le schede. Ognuna compare una sola volta, per quante schede siano aperte, e i passi di un job multistep e il job che stai guardando non generano notifiche.
