---
layout: default
title: Nell'app
nav_order: 5
translated_from: e50642331c035c5c0fdeccbd61a1e728ad0c54d9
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
- **Builder in attesa di approvazione**: [builder](../rte/builder.html#joining-the-controller) che hanno chiesto di unirsi. Apre **Connessioni > Builder**.
- **Repository con pull non riuscito**: [repository](../repositories/adding.html#the-repositories-page) il cui ultimo pull non è riuscito. Apre **Connessioni > Repository**.
- **Repository con push non riuscito**: repository il cui ultimo push non è riuscito. Apre **Connessioni > Repository**.

Un admin conta i job di tutti gli utenti, come un ruolo con `showAllJobLogs` o `manageAllJobs`; chiunque altro conta i propri. Un job multistep conta una volta, non ognuno dei suoi passi. Le righe dei job compaiono agli utenti che vedono la pagina Job; quelle di runner, builder e repository ai ruoli con `showSettings` o `showConnectionsSettings`. Un'etichetta si accorda con il suo contatore, al singolare per uno e al plurale per più.

Una riga lascia il menu da sola appena la sua causa è risolta: il job ripreso o interrotto, il runner approvato, il pull successivo riuscito. I contatori si aggiornano in tempo reale, senza ricaricare. Quando nulla è in attesa, la campanella non mostra alcun contatore e il suo menu dice **Niente in sospeso**.

Fino alla 7.10, la campanella contava solo i job e i runner in attesa di approvazione.

---

## Notifiche desktop

Le notifiche desktop compaiono sul tuo computer, fuori dal browser, così vieni a sapere dei tuoi job mentre lavori altrove. Le attivi per questo browser in **Profilo > Preferenze**, nella scheda **Notifiche** (dalla 7.3.0).

### Cosa ne genera una

- **Un job che hai avviato termina**: il modulo, com'è andato, e quanto è durato.
- **Un job attende la tua approvazione**: il modulo, il numero del job e chi l'ha avviato.

Un clic sulla prima apre quel job; un clic sulla seconda apre i job in attesa di approvazione.

### Prima di iniziare

- Il tuo ruolo deve permetterti di vedere i job (`showJobs`).
- Il browser chiede il permesso la prima volta; consentilo.
- Se il browser blocca il sito, l'interruttore resta disattivato e spiega come consentirlo.
- Il sito deve essere in `https`: il semplice `http` non può mostrare notifiche.

### Approva e Rifiuta sulla notifica

- Chrome ed Edge mostrano i pulsanti **Approva** e **Rifiuta** su una notifica di approvazione.
- Firefox e Safari mostrano la notifica senza di essi.
- Nemmeno un sito con un certificato autofirmato mostra pulsanti.

### Quando arrivano

- Solo mentre è aperta una scheda di AnsibleForms, anche in background.
- Una volta, per quante schede siano aperte.
- Non per i passi di un job multistep, solo per il job stesso.
- Non per il job che stai guardando.
