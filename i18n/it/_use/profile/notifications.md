---
layout: default
title: "Notifiche"
parent: "Il tuo profilo"
nav_order: 3
translated_from: 0c0a78f481f285877b81ca554bc2f7f54db22cd4
---

# Notifiche
{: .no_toc }

Le notifiche desktop sui tuoi job, e quali job ne generano una
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per chiunque segua dei job: averne notizia sul desktop mentre lavori in un'altra finestra.

Dalla 7.12.0 questa è una vista a sé, **Profilo > Notifiche**. Prima era una scheda in **Profilo > Preferenze** (dalla 7.3.0). Compare solo se il tuo ruolo ti permette di vedere i job (`showJobs`).

---

## Attivarle

Attiva **Notifiche desktop**, scegli cosa ne genera una, poi **Salva**. Le scelte compaiono sotto l'interruttore quando è attivo.

- Il browser chiede il permesso la prima volta; consentilo.
- Le scelte restano in questo browser, quindi impostale di nuovo in un altro. Una scelta fatta prima della 7.12.0 viene mantenuta.
- Se il browser blocca il sito, l'interruttore resta disattivato e lo dice: consenti le notifiche per il sito nelle impostazioni del browser, poi attivalo di nuovo.
- Il sito deve essere in `https`: il semplice `http` non può mostrare notifiche.

---

## Cosa ne genera una

Ogni evento ha una propria scelta, ed è **Disattivato**, per i tuoi job, o per quelli di tutti:

| Evento | Quando | Scelte | All'inizio |
|---|---|---|---|
| **Fine dei job** | Un job non avviato da una pianificazione o da **Esegui più tardi** termina, comunque sia finito | **I miei job**, **Job di tutti** | **I miei job** |
| **Job non riusciti** | Un job, anche pianificato, fallisce, è interrotto, rifiutato o abbandonato, o termina con un avviso | **I miei job**, **Job di tutti** | **Disattivato** |
| **Avvio dei job pianificati** | Una pianificazione o **Esegui più tardi** avvia un job | **Le mie pianificazioni**, **Tutte le pianificazioni** | **Disattivato** |
| **Fine dei job pianificati** | Termina un job avviato da una pianificazione o da **Esegui più tardi** | **Le mie pianificazioni**, **Tutte le pianificazioni** | **Disattivato** |
| **Job in attesa di approvazione** | Un job si ferma per un'approvazione | **Da approvare da me**, **Di tutti** | **Da approvare da me** |

- **Le mie pianificazioni** sono i job che hai pianificato con **Esegui più tardi**. Le pianificazioni ricorrenti non appartengono a nessuno, quindi solo **Tutte le pianificazioni** le comprende.
- **Da approvare da me** sono i job che puoi approvare.
- Le scelte **Di tutti** compaiono solo se il tuo ruolo vede tutti i job (`showAllJobLogs` o `manageAllJobs`).

Un job che corrisponde a più scelte notifica una volta sola.

---

## Quando arrivano

È l'app stessa a generarle, quindi deve essere aperta:

- Solo mentre è aperta una scheda di AnsibleForms, anche in background.
- Una volta, per quante schede siano aperte.
- Non per i passi di un job multistep, solo per il job stesso.
- Non per il job che stai guardando, né per l'approvazione di un job che hai avviato tu.

Un clic su una notifica apre il suo job; un clic su un'approvazione apre i job in attesa di approvazione.

---

## Approva e Rifiuta sulla notifica

In Chrome ed Edge la notifica di un'approvazione ha **Approva** e **Rifiuta**, che votano subito, senza commento.

- Firefox e Safari mostrano la notifica senza di essi.
- Nemmeno un sito con un certificato autofirmato mostra pulsanti.
- Dalla 7.12.0 si chiude da sola quando il job non attende più il tuo voto.

Gli altri modi di rispondere sono descritti in [Rispondere a un'approvazione](approvals/answering.html#where-you-can-answer).
