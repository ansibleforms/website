---
layout: default
title: "Log del server"
nav_order: 10
translated_from: 5a21053e013038afa1d7b7b60663d9c86a2ee0c2
---

# Log del server
{: .no_toc }

File di log, syslog, e per quanto tempo si conservano i job e le voci di audit
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## File di log

AnsibleForms scrive due log a rotazione giornaliera in [`LOG_PATH`](../customization/logging.html#env_LOG_PATH) (`%PERSISTENT_FOLDER%/logs`), comprime i giorni precedenti e li conserva per [`LOG_RETENTION_DAYS`](../customization/logging.html#env_LOG_RETENTION_DAYS) (90 per impostazione predefinita dalla 7.6.0, 30 prima; `0` conserva ogni file; una modifica nella pagina delle impostazioni si applica subito):

* `ansibleforms.<date>.log` : tutto ciò che è a livello [`LOG_LEVEL`](../customization/logging.html#env_LOG_LEVEL) o superiore
* `ansibleforms.errors.<date>.log` : solo gli errori

La console, letta con `docker logs` o `kubectl logs`, segue anch'essa `LOG_LEVEL` dalla 7.14.0; fino alla 7.13 aveva un proprio livello, `LOG_CONSOLE_LEVEL`. Il valore predefinito, `notice`, va bene per la produzione; usa `info` o `debug` solo durante la risoluzione dei problemi, e lascia [`ENABLE_DB_QUERY_LOGGING`](../customization/features.html#env_ENABLE_DB_QUERY_LOGGING) disattivata. Il livello si può cambiare nelle pagine delle impostazioni senza riavvio.

Dalla 7.14.0 ciò che funziona ancora ma verrà rimosso in una versione successiva, come una vecchia impostazione o variabile, viene registrato con un livello proprio, `deprecated`, invece di `warning`. Ogni `LOG_LEVEL` che mantiene gli avvisi mantiene anche questo. Una variabile che AnsibleForms non legge più, come `LOG_CONSOLE_LEVEL`, viene indicata lì all'avvio finché è ancora impostata.

---

## La pagina Log del server

La pagina, in **Osservabilità > Log**, mostra il log agli utenti con l'opzione di ruolo `showLogs`. Dalla 7.14.0 è una tabella di ogni riga del [periodo](../observability/#the-period) scelto accanto al titolo, oggi all'apertura, le più recenti in cima. Le sue schede confrontano il periodo con quello precedente:

| Scheda | Cosa conta |
|---|---|
| **Voci** | Ogni riga del periodo |
| **Errori** | Le righe di livello `error` e quelle più gravi |
| **Avvisi** | Le righe di livello `warning` |
| **Deprecato** | Le righe di livello `deprecated` |

Il grafico mostra lo stesso per giorno, e un clic su un giorno mostra solo quel giorno. La tabella viene riletta ogni 2 secondi finché comprende oggi. Le nuove righe attendono mentre leggi quelle più vecchie, e **Nuove righe** ti porta a esse.

La ricerca trova un testo nell'ora, nel livello o nel messaggio, in maiuscolo o in minuscolo. Una parte dell'id di una richiesta dà tutte le righe di quella richiesta. Un clic sull'intestazione di **Ora** filtra su un primo e un ultimo giorno, che allora sostituiscono il periodo, e quella di **Livello** sui livelli.

**Colonne** nasconde le colonne, ed **Esporta CSV** salva ogni riga che la ricerca e i filtri mantengono, non solo la pagina mostrata. Gli orari sono nel fuso orario delle tue [preferenze](../profile/preferences.html), ma i giorni e le ore del periodo e del grafico sono quelli del log, [`LOG_TZ`](../customization/logging.html#env_LOG_TZ).

Fino alla 7.13 la pagina mostrava un giorno alla volta come testo, le sue ultime `LOG_VIEW_LINES` righe, con una ricerca per espressione regolare e uno **Scarica** per l'intero giorno. Uno script ottiene ancora il file di un giorno da `/api/v2/log/download?date=2026-12-24`, quello di oggi senza una data.

---

## Righe JSON

Per un raccoglitore di log come Loki, ELK o Splunk, imposta [`LOG_FORMAT`](../customization/logging.html#env_LOG_FORMAT) a `json`. Ogni riga, nella console e nei file, è allora un oggetto JSON invece di `<time> <level>: <message>`:

```json
{"time":"2026-10-12T08:15:02.113Z","level":"notice","message":"App running on port 8000!","role":"all","host":"forms01"}
```

| Campo | Contenuto |
|-------|---------|
| `time` | L'ora, in ISO 8601 UTC |
| `level` | Il livello di log, `deprecated` compreso (dalla 7.14.0) |
| `message` | Il messaggio |
| `requestId` | La richiesta a cui appartiene la riga, quando è stata scritta mentre se ne serviva una |
| `traceId` | La [traccia](tracing.html) del job a cui appartiene la riga, nelle righe dell'avvio di un job tracciato (dalla 7.13.0) |
| `role` | Il ruolo del processo, [`AF_ROLE`](scaling.html), o `all` quando non è impostato |
| `host` | Il nome host della macchina o del container in cui gira il processo |

Ogni richiesta riceve un id: l'intestazione `X-Request-Id` inviata da un reverse proxy, o uno nuovo. Viene restituito nell'intestazione `X-Request-Id` della risposta e riportato da ogni riga scritta mentre la richiesta viene servita (come `[req <id>]` nelle righe di testo), così una richiesta si può seguire nel log e confrontare con quelle del proxy. Una modifica nella pagina delle impostazioni si applica subito.

---

## Syslog

I server syslog si gestiscono in **Impostazioni > Connessioni > Syslog**, così un server syslog o un SIEM riceve il log man mano che viene scritto. Puoi aggiungere più server, e ognuno ha le sue impostazioni:

| Impostazione | Cosa fa |
|---------|--------------|
| Abilitato | Solo i server abilitati ricevono qualcosa, così un server si può mettere in pausa senza eliminarlo; anche **Abilita** e **Disabilita** nel suo menu di riga lo commutano |
| Protocollo | `udp4` (predefinito), `udp6`, `tcp4`, `tcp6`, `tls4`, `tls6`, `unix` o `unix-connect` |
| Host e porta | Il server a cui inviare, porta `514` per impostazione predefinita; un protocollo `unix` richiede invece il percorso di un socket |
| Riceve | Il log del server, le voci di audit, o entrambi (il predefinito per un nuovo server) |
| Livello | Il livello più basso del log del server che riceve, `info` per impostazione predefinita; le voci di audit vengono sempre inviate. Una riga `deprecated` viene inviata come avviso |
| Formato | `BSD` (RFC 3164, il predefinito) o `RFC 5424` |
| Nome dell'app | Il nome che portano le righe, `AnsibleForms` per impostazione predefinita |
| Host di origine | Il nome host che portano le righe, `localhost` per impostazione predefinita |

Una modifica si applica su ogni nodo senza riavvio, e la pagina del server ha un pulsante **Invia messaggio di prova** che gli invia un messaggio di prova. Un server non raggiungibile non ferma mai l'applicazione: l'errore viene scritto nella console.

Dalla 7.3.0 i server syslog richiedono i diritti completi sulle impostazioni, l'opzione di ruolo [`showSettings`](../repositories/role-options.html): l'accesso alle sole impostazioni delle connessioni non basta, perché un server syslog riceve il log del server e le voci di audit.

Le variabili `LOG_SYSLOG_*` delle versioni precedenti sono deprecate dalla 7. Il primo avvio che trova [`LOG_SYSLOG_HOST`](../customization/logging.html#env_LOG_SYSLOG_HOST) impostata le importa una volta come server `syslog`, che riceve il log del server come prima, e da quel momento le ignora. Rimuovile dall'ambiente dopo quel primo avvio, e gestisci il server nella pagina delle impostazioni.

---

## Conservazione

Due attività giornaliere con un'impostazione evitano che il database cresca senza limiti:

| Variabile | Predefinito | Esecuzione | Rimuove |
|----------|---------|---------|---------|
| [`AUDIT_RETENTION_DAYS`](../customization/retention.html#env_AUDIT_RETENTION_DAYS) | `365` | 3:30 | Le voci di audit più vecchie di così |
| [`JOB_RETENTION_DAYS`](../customization/retention.html#env_JOB_RETENTION_DAYS) | `90` | 2:30 | I job terminati più vecchi di così, con il loro output |

`0` conserva tutto per entrambe. Altre due attività giornaliere fanno pulizia: alle 3:00 vengono rimossi i refresh token salvati più vecchi di 30 giorni, le revoche di token scadute e i token API scaduti, e alle 4:00 i [job salvati](../jobs/stored-jobs.html) la cui scadenza è passata, o che nessuno ha usato per [`STORED_JOB_UNUSED_DAYS`](../customization/retention.html#env_STORED_JOB_UNUSED_DAYS) (dalla 7.7.0, `0` per impostazione predefinita: mai). Gli orari sono nel fuso orario di [`LOG_TZ`](../customization/logging.html#env_LOG_TZ), e le esegue il worker.

Questi sono gli orari predefiniti. Dalla 7.8.0 ognuna di queste attività è un'[attività di sistema](../jobs/system-tasks.html) sotto **Job > Sistema**, dove un admin cambia quando gira, la disattiva (dalla 7.9.0) e vede ogni esecuzione con il suo risultato.

L'output dei job è di solito la tabella che cresce più in fretta: la pagina **Stato** ne riporta la dimensione e avvisa quando supera 1 GB senza una conservazione impostata. I job in esecuzione e quelli in attesa di approvazione non vengono mai rimossi. Scegli una conservazione dei job adatta ai tuoi requisiti di audit, e conserva il registro di audit almeno altrettanto a lungo.
