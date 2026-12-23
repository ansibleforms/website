---
layout: default
title: "Mail"
parent: "Canali"
nav_order: 1
translated_from: a49cc61a5d7bcb893b5236725a1d13ae0862dbd7
---

# Mail
{: .no_toc }

Mail tramite un server SMTP, e il server mail predefinito
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## A cosa serve

Un canale mail è un server mail tramite cui AnsibleForms invia: le richieste di approvazione che un modulo chiede, le sue notifiche dei job e le mail dell'app stessa. Può essere un server SMTP, o Microsoft 365 dalla 7.6.0, descritto in [Microsoft 365](microsoft-365.html). Puoi tenerne più di uno, per esempio uno per reparto, e un modulo ne sceglie uno indicandolo in `channels:`. Un modulo che non indica nessun canale mail invia le sue mail tramite quello **predefinito**.

---

## Cosa ti serve prima

L'indirizzo e la porta del server mail, se usa TLS, e l'account con cui accede, se ce n'è uno. In AnsibleForms questi vanno in una credenziale: in [Connessioni > Credenziali](../credentials.html), crea una credenziale **smtp** che contiene **Server mail**, **Porta mail**, **Usa TLS** e l'accesso. Un relay che accetta mail senza accesso riceve una credenziale smtp con **Nessun accesso**: solo server, porta e TLS, né utente né password.

---

## Aggiungerlo

In **Connessioni > Notifiche**, **Aggiungi canale di notifica**, dagli un nome come `mail-ops` e scegli il tipo **Mail**. Seguono due passaggi:

- **Credenziali**: la **Credenziale** che hai creato, quella smtp, o una Microsoft Entra ID per inviare tramite Microsoft 365. Con Entra ID compare anche **Invia tramite**; vedi [Microsoft 365](microsoft-365.html).
- **Mittente**: **Mittente mail**, l'indirizzo da cui i destinatari vedono arrivare la mail, come `ansibleforms@example.com`.

Il primo canale mail diventa il predefinito.

---

## Il canale mail predefinito

Un solo canale mail alla volta è il predefinito, contrassegnato da una pillola **Predefinito** nell'elenco. **Imposta come predefinito** nel menu di una riga lo sposta su un altro canale, come fa l'interruttore **Predefinito** nella scheda **Dettagli** della pagina di un canale.

Dalla 7.6.0, l'app non invia nessuna mail finché nessun canale mail è il predefinito, o finché quello predefinito è disattivato; solo un modulo che indica un proprio canale mail invia comunque tramite quello. Prima della 7.6.0, le impostazioni mail stavano nella pagina delle impostazioni; l'aggiornamento le ha trasformate in un canale mail predefinito chiamato `default`, con una nuova credenziale smtp `mail-login` per il suo accesso.

---

## Canali più vecchi con un server proprio

Un canale creato prima che le credenziali contenessero un server mantiene nella sua pagina **Server mail**, **Porta mail** e **Usa TLS** propri, e accede con l'accesso della sua credenziale. Un canale senza alcuna credenziale è un relay: invia senza accesso tramite il server della sua pagina. Appena un canale indica una credenziale che ha un server, il server digitato sul canale viene dimenticato.

---

## Cosa invia

Una richiesta di approvazione è una mail con il titolo e il messaggio del modulo e, dalla 7.12.0, tre pulsanti: **Approva**, **Rifiuta** e **Apri il job**. Approva e Rifiuta aprono l'esame del job in AnsibleForms con quella scelta pronta; l'approvatore conferma comunque lì. Una notifica di job è una mail con il suo titolo, il suo testo e un pulsante verso il job; quando un job termina, il testo è l'output del job. Finché l'**URL radice pubblica** (**Sistema > Generale**, scheda **Server**) è vuoto, nessuna delle due viene inviata e il log lo dice, anche se **Invia prova** funziona.

---

## Come codice

In un repository o nel config seed, un canale mail indica la sua credenziale:

```yaml
controller_notifications:
  - name: mail-ops
    type: mail
    credential: smtp-login
    from_address: ansibleforms@example.com
    is_active: true          # il canale mail predefinito
```

Nel [config seed](../seed/), la stessa voce va sotto `notifications:` (`notification_channels:` prima della 7.8.0, ancora letto ma deprecato); le vecchie chiavi `mail_*` sotto `settings:` funzionano ancora ma sono anch'esse deprecate. Vedi [Come codice](../notifications/as-code.html).

---

## Provare

**Invia prova** chiede un indirizzo e vi invia una mail di prova tramite il canale così come è salvato. Funziona su un canale disattivato, e se non riesce, la finestra di dialogo dice perché.
