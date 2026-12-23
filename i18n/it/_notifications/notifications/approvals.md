---
layout: default
title: "Richieste di approvazione"
nav_order: 3
translated_from: 7141b3c80d8dfe51f975d9fc7707a3d260a313f5
---

# Richieste di approvazione
{: .no_toc }

Chiedere un'approvazione via mail o in chat, e decidere dal messaggio
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Come funziona

Quando un job raggiunge un [punto di approvazione](../forms/approval.html), si ferma e attende una decisione. AnsibleForms invia allora una richiesta di approvazione alle persone che possono decidere, via mail, in una chat, o entrambe. Leggono cosa vuole fare il job e rispondono dal messaggio stesso.

Una modifica a un database di produzione, per esempio:

1. Ann avvia il modulo; il job si ferma alla sua approvazione.
2. Il team DBA riceve una mail e un messaggio nel suo canale Teams.
3. Maria tocca **Approva** sul telefono, conferma, e il job parte.
4. Il canale Teams riceve una breve nota: "Job 42: approved by maria at 10:42".

---

## Chi viene interpellato

L'approvazione indica dove va la sua richiesta, in due liste:

- `notifications`: gli indirizzi mail che ricevono la mail di approvazione.
- `channels`: i [canali di notifica](../notification-channels.html) che la ricevono come messaggio.

```yaml
approval:
  title: Production database change
  message: Change $(db_name) on $(environment)
  notifications:
    - dba-team@example.com
  channels:
    - dba-teams
    - dba-slack
  roles:
    - dba
```

Alcuni dettagli:

- Un canale mail in `channels` invia la mail di approvazione tramite quel server.
- Chi può decidere viene da `roles`, `groups` e `users`, non da queste liste.
- Inviare una richiesta a qualcuno non lo rende un approvatore.

### Con le fasi

Quando l'approvazione ha delle [fasi](../forms/approval.html), ogni fase chiede quando inizia:

- Il suo titolo dice di quale fase si tratta: "Production database change: DBAs (stage 2 of 2)".
- Una fase può indicare le proprie `notifications` e `channels`.
- Una fase che non ne indica usa quelle dell'approvazione.

Così il responsabile del team può essere interpellato via mail, e i DBA più tardi nel loro canale.

---

## Decidere dal messaggio

Dalla 7.12.0 ogni richiesta porta tre pulsanti:

- **Approva**: apre la revisione del job con Approva pronto.
- **Rifiuta**: apre la revisione del job con Rifiuta pronto.
- **Apri il job**: apre la pagina del job.

Dove compaiono:

- **Mail, Microsoft Teams e Slack**: come pulsanti.
- **Telegram**: come link nel testo.
- **Webhook**: come {% raw %}`{{approveLink}}`{% endraw %} e {% raw %}`{{rejectLink}}`{% endraw %}, per il suo contenuto.

Approva e Rifiuta portano ad AnsibleForms, dove l'approvatore conferma con un clic. Chi non ha eseguito l'accesso accede prima, single sign-on compreso, e arriva alla stessa finestra di dialogo. Con un'[app Slack](../notification-channels/slack.html#voting-from-slack), gli approvatori votano invece in Slack stesso.

### Perché un link è sicuro

- Il link non decide nulla da solo: l'approvatore conferma comunque.
- Il voto è verificato come ogni altro, quindi solo un approvatore di quella fase può darlo.
- Uno scanner di mail o un'anteprima di chat che apre il link non cambia nulla.
- Un link di una fase conclusa dice che l'approvazione è già decisa.

Un link è fatto come `https://af.example.com/jobs/42?decide=approve&round=89c3...`.

### Cosa serve ai link

I link sono costruiti dall'indirizzo dell'app stessa, l'**URL radice pubblica** in **Sistema > Generale**, nella scheda **Server** (vedi [Dietro un reverse proxy](../production/reverse-proxy.html)). Senza di esso, non viene inviata nessuna mail di approvazione, e le richieste in Teams, Telegram e Slack non hanno link. Solo un'[app Slack](../notification-channels/slack.html#voting-from-slack) conserva i suoi Approva e Rifiuta, che votano in Slack.

---

## Una volta decisa una fase

Dalla 7.12.0 i canali sanno anche come è finita ogni fase, così nessuno apre una richiesta a cui qualcun altro ha già risposto.

- **Microsoft Teams e Slack**: un breve seguito quando la fase finisce.
- **Telegram**: il suo messaggio viene modificato a ogni voto, e perde i suoi link alla fine.
- **App Slack**: il suo messaggio viene modificato a ogni voto, e perde i suoi pulsanti alla fine.
- **Mail e webhook**: nient'altro dopo la richiesta.

Un seguito dice come è finita la fase e chi ha deciso:

- "Job 42: approved by maria at 10:42"
- "Job 42: rejected by tom at 11:05"
- lo stesso per una fase scaduta, interrotta, o il cui job è stato eliminato.

Arriva una volta per fase, per quante persone votino, così una fase che richiede tre approvazioni non riempie il canale. Gli orari sono nel fuso orario dell'app (**Impostazioni > Aspetto > Valori predefiniti**). Il voto di un delegato dice per chi: "approved by john, for ldap/maria" (vedi [Delega](../forms/approval.html)).
