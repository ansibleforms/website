---
layout: default
title: "Orari e fine"
parent: "Pianificazioni"
nav_order: 3
translated_from: f960a5558cd4baa6295a0ce7897a851b444eb9dc
---

# Orari e fine
{: .no_toc }

Con un cron, con una regola di ricorrenza o una volta sola, e quando si ferma
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli utenti con `allowScheduledJobs`: quando gira una pianificazione, e quando finisce.

---

## La tempistica di una pianificazione

Una pianificazione è temporizzata in uno di tre modi, scelto sotto **Tipo di pianificazione** nella sua scheda **Pianificazione**; la rrule è nuova nella 7.8.0.

| Pianificazione | Gira | Vedi |
|---|---|---|
| **Cron** | In modo ricorrente, secondo un'espressione cron nel fuso orario del server | [Espressioni cron e fuso orario](#cron-expressions-and-time-zone) |
| **Regola di ricorrenza (rrule)** | In modo ricorrente, secondo una regola iCal nel proprio fuso orario | [Regole di ricorrenza](#recurrence-rules) |
| **Esecuzione una tantum** | Una volta, a una data e un'ora | [Come gira una pianificazione](running.html#how-a-schedule-runs) |

Con un cron o una rrule, l'editor mostra le prossime tre esecuzioni, e le ferma alla fine della pianificazione. Cambiare la tempistica mantiene solo quella scelta: una pianificazione passata da un cron a una rrule perde il suo cron.

---

## Espressioni cron e fuso orario

Una pianificazione ricorrente può accettare un'espressione cron standard a 5 campi: minuto, ora, giorno del mese, mese e giorno della settimana.

| Espressione | Esegue |
|---|---|
| `*/15 * * * *` | Ogni 15 minuti |
| `0 2 * * *` | Ogni giorno alle 02:00 |
| `30 7 * * 1-5` | Dal lunedì al venerdì alle 07:30 |
| `0 0 1 * *` | A mezzanotte del primo giorno di ogni mese |

L'editor cron descrive l'espressione a parole, offre preimpostazioni e mostra in anteprima le prossime esecuzioni. Il server rifiuta un'espressione che non può eseguire, o una che non può mai verificarsi. Altri esempi, e le funzionalità cron che l'editor non accetta, sono nelle FAQ alla voce [Quali espressioni cron posso usare?](../../faq.html#which-cron-expressions-can-i-use).

{: .note }
> Le pianificazioni cron girano nel fuso orario del server, impostato con [`LOG_TZ`](../../customization/logging.html#env_LOG_TZ) (predefinito `UTC`), non nel fuso orario del tuo profilo o del tuo browser. L'editor cron mostra in anteprima le prossime esecuzioni in quello stesso fuso.

---

## Regole di ricorrenza

Dalla 7.8.0 una pianificazione ricorrente può accettare invece una regola di ricorrenza iCal (rrule), che gira in un fuso orario tutto suo.

```text
DTSTART;TZID=Europe/Brussels:20261020T020000 RRULE:FREQ=DAILY;INTERVAL=1
DTSTART:20261019T060000Z RRULE:FREQ=WEEKLY;INTERVAL=1;BYDAY=MO
DTSTART;TZID=America/New_York:20261101T073000 RRULE:FREQ=MONTHLY;INTERVAL=1;BYDAY=MO,TU,WE,TH,FR;BYSETPOS=-1
```

La prima gira ogni giorno alle 02:00 a Bruxelles, la seconda ogni lunedì alle 06:00 UTC, la terza l'ultimo giorno feriale di ogni mese alle 07:30 a New York. Una regola sta su una riga, con le sue parti separate da spazi:

| Parte | Cosa dice |
|---|---|
| `DTSTART` | La prima esecuzione, con un `TZID` (una zona IANA come `Europe/Brussels`, o un offset come `UTC+5` o `GMT-3`), o in UTC terminando con `Z` |
| `RRULE` | Quando si ripete: `FREQ` con un `INTERVAL` di almeno 1, e `BYDAY`, `BYHOUR`, `BYMONTHDAY`, `COUNT`, `UNTIL` … secondo necessità; una o più |
| `EXRULE` | Facoltativa: una regola di esecuzioni da saltare |

Il server rifiuta una regola che non può eseguire, e dice perché:

- nessun `DTSTART`, più di uno, o uno senza fuso orario, e `EXDATE` o `RDATE`;
- una regola senza `INTERVAL`, `FREQ=SECONDLY`, `BYDAY` con un numero (`5MO`), o `COUNT` insieme a `UNTIL`;
- `COUNT` oltre 999, un numero `BYxxx` fuori dal suo intervallo (`BYHOUR` da 0 a 23, `BYSETPOS` da 1 a 366 o da -366 a -1 …), un `WKST` che non è un giorno della settimana, un `DTSTART` o `UNTIL` che non è una data reale (`20300230`), o una parte data due volte in una regola;
- una regola che non scatta mai: nessuna esecuzione nei 50 anni dopo il suo `DTSTART`, come `FREQ=HOURLY;INTERVAL=2;BYHOUR=1` a partire dalla mezzanotte, che incontra solo le ore pari.

L'editor è una casella di testo: una nuova rrule parte come ogni giorno a mezzanotte nel fuso orario del tuo browser. Dice subito perché una regola verrebbe rifiutata, altrimenti mostra le sue prossime tre esecuzioni nel fuso della regola, o **Questa rrule non ha più esecuzioni in programma.** quando il suo `UNTIL` o `COUNT` è passato. Un orario saltato da un cambio dell'ora legale gira quando l'orologio lo raggiunge (le 02:30 girano alle 03:30 la notte in cui l'orologio passa dalle 02:00 alle 03:00), come fa un cron; un orario che l'orologio mostra due volte gira una volta, alla prima.

---

## La fine di una pianificazione

Dalla 7.8.0 una pianificazione temporizzata da un cron o da una rrule può terminare; sotto **Termina** nella sua scheda **Pianificazione**, scegli un'opzione.

| Termina | La pianificazione termina |
|---|---|
| **Mai** | Mai: il valore predefinito, e quello di ogni pianificazione precedente alla 7.8.0 |
| **In una data** | Alla data e all'ora scelte: nessuna esecuzione dopo |
| **Dopo** … **esecuzioni** | Una volta avviati in tutto quel numero di job, quelli elencati nella sua scheda **Esecuzioni**; il campo dice quanti finora |

**Quando termina**, viene disattivata (**Disattivala**, il valore predefinito) o eliminata (**Rimuovila**). L'attività di sistema **Termina le pianificazioni concluse** applica le fini ogni minuto, e una pianificazione che raggiunge il suo numero di esecuzioni termina subito dopo l'ultima. L'`UNTIL` o il `COUNT` propri di una rrule valgono comunque; la fine si aggiunge a essi.

Una pianificazione una tantum non ha fine: termina con la sua esecuzione. Il suo interruttore **Rimuovi dopo l'esecuzione**, attivo per impostazione predefinita, la elimina dopo l'esecuzione; disattivato, la pianificazione viene disattivata dopo l'esecuzione e conservata con il suo esito.
