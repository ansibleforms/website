---
layout: default
title: "Nell'app"
nav_order: 4
translated_from: 51e4221fd12c360c915004f63f0edfad73fe34b9
---

# Nell'app
{: .no_toc }

La campanella nell'intestazione e le notifiche del tuo desktop
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## La campanella

La campanella nell'intestazione raccoglie ciò che ti aspetta, così vedi a colpo d'occhio se qualcosa ha bisogno di te. Dalla 7.11.0 mostra un contatore rosso di tutto ciò che è in attesa, e un clic apre un menu che elenca solo i tipi di cose in attesa, ognuno con il proprio contatore arancione. Un clic su una riga apre la pagina dove te ne occupi.

Le righe, nell'ordine in cui il menu le mostra:

- **Job in pausa**: job in pausa che attendono di proseguire. Apre **Job > In pausa**.
- **Job in attesa di approvazione**: job in attesa di un'approvazione che puoi dare. Apre **Job > In attesa di approvazione**.
- **Runner in attesa di approvazione**: [runner](../runners/list.html#approving-a-runner) che hanno chiesto di unirsi. Apre **Connessioni > Runner**.
- **Builder in attesa di approvazione**: [builder](../rte/builder/installing.html#joining-the-controller) che hanno chiesto di unirsi. Apre **Connessioni > Builder**.
- **Repository con pull non riuscito**: [repository](../repositories/adding.html#the-repositories-page) il cui ultimo pull non è riuscito. Apre **Connessioni > Repository**.
- **Repository con push non riuscito**: repository il cui ultimo push non è riuscito. Apre **Connessioni > Repository**.

Per i job in pausa, un admin conta quelli di tutti gli utenti, come un ruolo con `showAllJobLogs` o `manageAllJobs`; chiunque altro conta i propri. Per le approvazioni, un admin conta ogni job in attesa, chiunque altro quelli che può approvare, anche per un utente che sostituisce; un job su cui hai già votato non conta più. Un job multistep conta una volta, non ognuno dei suoi passi. Le righe dei job compaiono agli utenti che vedono la pagina Job; quelle di runner, builder e repository ai ruoli con `showSettings` o `showConnectionsSettings`. Un'etichetta segue il suo contatore, ma in italiano resta uguale: **Job in pausa** per uno e **Job in pausa** per più.

Una riga lascia il menu da sola appena la sua causa è risolta: il job ripreso o interrotto, il runner approvato, il pull successivo riuscito. I contatori si aggiornano in tempo reale, senza ricaricare. Quando nulla è in attesa, la campanella non mostra alcun contatore e il suo menu dice **Niente in sospeso**.

Fino alla 7.10, la campanella contava solo i job e i runner in attesa di approvazione.

---

## Notifiche desktop

Le notifiche desktop compaiono sul tuo computer, fuori dal browser, così sai dei tuoi job mentre lavori altrove: quando uno termina o fallisce, quando una pianificazione ne avvia uno, o quando uno attende la tua approvazione.

Ogni utente le attiva per il proprio browser in **Profilo > Notifiche**: vedi [Notifiche](../profile/notifications.html) in Il tuo profilo.
