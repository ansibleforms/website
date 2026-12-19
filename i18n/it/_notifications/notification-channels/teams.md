---
layout: default
title: Microsoft Teams
parent: Canali di notifica
nav_order: 2.5
translated_from: 745271bd6fa254e117784569f7599d25c5d5011c
---

# Microsoft Teams
{: .no_toc }

Una scheda in un canale Teams, tramite un webhook di Workflows
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A cosa serve

Un canale Microsoft Teams pubblica schede in un canale di un team, per esempio il canale General del team Operations: un'esecuzione notturna di patch fallita, o una richiesta di approvazione con pulsanti. AnsibleForms pubblica tramite un webhook di Workflows, un indirizzo segreto che Teams ti dà per quel canale, così Teams non ha mai bisogno di raggiungere AnsibleForms.

---

## Creare il webhook in Teams

Il webhook è un workflow del canale:

1. In Teams, sul canale, apri **...** e scegli **Workflows**.
2. Scegli **Post to a channel when a webhook request is received**, dagli un nome e conferma il team e il canale.
3. Copia l'URL che il workflow mostra una volta creato.

Ogni canale Teams ha bisogno di un workflow proprio: per due canali, aggiungi due workflow e due canali in AnsibleForms.

---

## Aggiungerlo

In **Connessioni > Notifiche**, **Aggiungi canale di notifica**, dagli un nome come `ops-teams` e scegli il tipo **Microsoft Teams**. Il passaggio **Webhook** chiede una cosa, il **Webhook**: incolla l'URL che hai copiato.

Chiunque abbia quell'indirizzo può pubblicare nel tuo canale, quindi AnsibleForms lo tratta come un segreto: è salvato cifrato e non viene più mostrato una volta salvato. Per cambiarlo, incollane uno nuovo.

---

## Cosa pubblica

Ogni messaggio è un'Adaptive Card con il suo titolo in grassetto, il suo testo, e dei pulsanti sotto:

- Una [notifica di job](../notifications/jobs.html) ha un pulsante, verso il job.
- Una [richiesta di approvazione](../notifications/approvals.html) ha, dalla 7.12.0, **Approva**, **Rifiuta** e **Apri il job**. Approva e Rifiuta aprono la revisione del job in AnsibleForms con quella scelta pronta; l'approvatore conferma comunque lì, dopo aver eseguito l'accesso se serve. Teams non può raccogliere un voto dentro la scheda stessa senza un bot che Microsoft chiama su un indirizzo pubblico, di cui AnsibleForms non ha bisogno.
- Quando una fase di approvazione è decisa, arriva una breve scheda di seguito, come "Job 42: approved by maria at 10:42", con un pulsante verso il job (dalla 7.12.0). Una scheda pubblicata non si può cambiare, quindi il seguito è il modo in cui il canale viene a sapere l'esito.

Senza **URL radice pubblica** (**Sistema > Generale**, scheda **Server**) le schede non hanno pulsanti, perché non c'è un indirizzo a cui puntare.

---

## Come codice

In un repository o nel config seed, il webhook viene da una variabile d'ambiente, così non finisce mai in git:

```yaml
controller_notifications:
  - name: ops-teams
    type: teams
    webhook_url: ${TEAMS_WEBHOOK}
```

Vedi [Come codice](../notifications/as-code.html).

---

## Provare

**Invia prova**, sulla pagina del canale o nel menu della sua riga, pubblica una scheda di prova nel canale Teams. La prova usa il canale così come è salvato, quindi salva prima le tue modifiche, e funziona su un canale disattivato. Se non riesce, la finestra di dialogo dice perché.
