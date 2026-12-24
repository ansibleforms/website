---
layout: default
title: "Slack"
parent: "Canali"
nav_order: 3
redirect_from:
  - /notification-channels/slack-and-teams.html
translated_from: 8d2f2ee8ce1f454f4a39fa11bc06d3116e03c9e8
---

# Slack
{: .no_toc }

Un messaggio in un canale Slack, tramite un webhook in entrata
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A cosa serve

Un canale Slack pubblica messaggi in un canale del tuo workspace Slack, per esempio `#ops`: un'esecuzione notturna di patch fallita, o una richiesta di approvazione su cui il team può agire dal telefono. AnsibleForms pubblica tramite un webhook in entrata, un indirizzo segreto che Slack ti dà per quel canale, così Slack non ha mai bisogno di raggiungere AnsibleForms.

Pubblica in uno di due modi, la sua **Consegna**. Un **Webhook in entrata** è il più semplice: i suoi pulsanti Approva e Rifiuta aprono AnsibleForms, dove l'approvatore conferma. Un'**App Slack**, dalla 7.12.0, permette agli approvatori di votare in Slack stesso, come spiega [Votare da Slack](#voting-from-slack).

---

## Creare il webhook in Slack

Un webhook in entrata appartiene a un'app Slack, che crei una volta per il tuo workspace:

1. Su [api.slack.com/apps](https://api.slack.com/apps), scegli **Create New App**, poi **From scratch**, e scegli il tuo workspace.
2. In **Incoming Webhooks**, attiva **Activate Incoming Webhooks**.
3. Scegli **Add New Webhook to Workspace**, scegli il canale, come `#ops`, e autorizzalo.
4. Copia l'URL del webhook. Inizia con `https://hooks.slack.com/services/`.

Ogni canale Slack ha bisogno di un webhook proprio: per `#ops` e `#dba-approvals`, aggiungi due webhook e due canali in AnsibleForms.

---

## Aggiungerlo

In **Connessioni > Notifiche**, **Aggiungi canale di notifica**, dagli un nome come `ops-slack` e scegli il tipo **Slack**. Nel passaggio **Consegna** (dalla 7.12.0) lascia **Webhook in entrata**. Il passaggio **Webhook** chiede una cosa, il **Webhook**: incolla l'URL che hai copiato.

Chiunque abbia quell'indirizzo può pubblicare nel tuo canale, quindi AnsibleForms lo tratta come un segreto: è salvato cifrato e non viene più mostrato una volta salvato. Per cambiarlo, incollane uno nuovo.

---

## Cosa pubblica

Ogni messaggio ha il suo titolo in grassetto, il suo testo, e dei pulsanti sotto:

- Una [notifica di job](../notifications/jobs.html) ha un pulsante, verso il job.
- Una [richiesta di approvazione](../notifications/approvals.html) ha, dalla 7.12.0, **Approva**, **Rifiuta** e **Apri il job**. Approva e Rifiuta aprono l'esame del job in AnsibleForms con quella scelta pronta; l'approvatore conferma comunque lì, dopo aver eseguito l'accesso se serve.
- Quando una fase di approvazione è decisa, arriva un breve seguito, come "Job 42: approved by maria at 10:42", con un pulsante verso il job (dalla 7.12.0). Un messaggio pubblicato tramite un webhook non si può cambiare in seguito, quindi il seguito è il modo in cui il canale viene a sapere l'esito.

Senza **URL radice pubblica** (**Sistema > Generale**, scheda **Server**) i messaggi non hanno pulsanti, perché non c'è un indirizzo a cui puntare. Restano solo Approva e Rifiuta di un'app Slack, perché votano in Slack.

---

## Come codice

In un repository o nel config seed, il webhook viene da una variabile d'ambiente, così non finisce mai in git:

```yaml
controller_notifications:
  - name: ops-slack
    type: slack
    webhook_url: ${SLACK_WEBHOOK}
```

Vedi [Come codice](../notifications/as-code.html).

---

## Provare

**Invia prova**, sulla pagina del canale o nel menu della sua riga, pubblica un messaggio di prova nel canale Slack. La prova usa il canale così come è salvato, quindi salva prima le tue modifiche, e funziona su un canale disattivato. Se non riesce, la finestra di dialogo dice perché.

---

## Votare da Slack

Dalla 7.12.0 un canale Slack può pubblicare tramite un'app Slack invece di un webhook. Le sue richieste di approvazione portano allora i pulsanti **Approva** e **Rifiuta** che votano in Slack stesso, dopo che Slack chiede all'approvatore di confermare. Il messaggio viene modificato a ogni voto, come "Approved by maria at 10:42. 1 of 2 approvals.", e perde i suoi pulsanti una volta decisa la fase.

Nulla su internet ha bisogno di raggiungere AnsibleForms. È AnsibleForms ad aprire una connessione verso Slack (Slack la chiama Socket Mode), e i clic tornano attraverso di essa.

### Creare l'app Slack

1. Su [api.slack.com/apps](https://api.slack.com/apps), scegli **Create New App**, poi **From an app manifest**, e scegli il tuo workspace.
2. Incolla il manifest qui sotto e crea l'app.
3. In **Basic Information**, crea un **App-Level Token** con lo scope `connections:write`. Inizia con `xapp-`.
4. In **Install App**, installala nel tuo workspace e copia il **Bot User OAuth Token**. Inizia con `xoxb-`.
5. Nel canale Slack, invita il bot con `/invite @AnsibleForms`, poi copia l'ID del canale dal fondo dei suoi dettagli, come `C0123456789`.

```yaml
display_information:
  name: AnsibleForms
features:
  bot_user:
    display_name: AnsibleForms
oauth_config:
  scopes:
    bot:
      - chat:write
      - users:read
      - users:read.email
settings:
  interactivity:
    is_enabled: true
  socket_mode_enabled: true
```

Crea un'app Slack per ogni istanza di AnsibleForms. Slack consegna ogni clic a una sola connessione di un'app, quindi un'istanza di test e una di produzione che condividono un'app perderebbero ciascuna dei clic.

### Aggiungerlo in AnsibleForms

Prima salva ogni token in una credenziale di tipo **api** in **Connessioni > Credenziali**, con il token come password: una per il token del bot, una per il token dell'app. Poi aggiungi il canale con il tipo **Slack** e la consegna **App Slack**. Chiede la credenziale **Token del bot** e la credenziale **Token dell'app**, poi l'**ID del canale**.

Una volta salvato, la pagina del canale mostra la sua **Connessione**: connesso, o perché no. **Invia prova** verifica entrambi i token e pubblica un messaggio di prova, così un bot che non è stato invitato nel canale si nota subito.

### Chi vota

Chi clicca è l'utente di AnsibleForms con lo stesso indirizzo email del suo account Slack: un utente locale, o un utente di una directory o del single sign-on che ha già eseguito l'accesso ad AnsibleForms. Il suo voto conta come uno dato nell'app: valgono gli approvatori dell'approvazione, le deleghe, il numero di approvazioni necessarie e la regola per cui un richiedente non approva il proprio job. L'output del job lo dice, come "approved by maria, in Slack".

Quando un clic non può contare, solo chi ha cliccato vede il perché in Slack: la sua email non corrisponde a nessun utente, più utenti hanno la stessa, non è un approvatore di questa fase, o la fase è già decisa.

### Come codice

Un canale con app Slack nomina le sue due credenziali, qui dichiarate accanto a esso, con i token in variabili d'ambiente:

```yaml
controller_credentials:
  - name: slack-bot
    credential_type: api
    password: ${SLACK_BOT_TOKEN}

  - name: slack-app
    credential_type: api
    password: ${SLACK_APP_TOKEN}
controller_notifications:
  - name: dba-slack
    type: slack
    delivery: app
    chat_id: C0123456789
    token_credential: slack-bot
    app_token_credential: slack-app
```

Un canale con un'app Slack chiama `https://slack.com/api`. Per un altro Slack, come GovSlack, imposta su di esso `api_url` sull'indirizzo della sua Web API: non ha un campo nell'app.
