---
layout: default
title: "Stato"
nav_order: 5
translated_from: 5ef83be5b4dd529b56f7c7bb0a9b529a97eda2a8
---

# Stato
{: .no_toc }

Lo stato di salute dell'istanza e dei sistemi da cui dipende
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Controlli

La pagina **Stato**, in **Osservabilità > Panoramica**, mostra agli utenti con l'opzione di ruolo `showSettings` o `showObservability` come sta l'istanza. Si limita a leggere, quindi aggiornarla non invia mai mail né lancia job. Ha due schede, e il numero di problemi compare sull'etichetta della scheda **Controlli**.

Ogni controllo è verde (sano), ambra (richiede attenzione) o rosso (un problema), con i suoi dettagli quando si espande la riga:

| Controllo | Cosa guarda |
|-------|------------------|
| Connessione al database | Il database risponde |
| Utente del database | Ambra quando l'utente ha diritti su ogni database, come `root`, invece che solo su `AnsibleForms.*` |
| Schema del database | Ogni tabella, colonna e indice di questa versione esiste, e quale patch non è riuscita quando non è così; ambra quando manca solo un indice |
| Pianificatore | Un worker esegue le attività di sistema, e nessuna di esse ha smesso di essere pianificata |
| Nodi | I processi nel database, ambra quando eseguono versioni diverse |
| Job | I job in esecuzione e quelli in attesa di approvazione, ambra quando un job gira da più di 24 ore |
| Strumenti di backup | Il comando di dump di [`MYSQLDUMP_COMMAND`](../customization/retention.html#env_MYSQLDUMP_COMMAND) esiste, e la sua versione |
| Ultimo backup | Ambra quando non ce n'è nessuno o il più recente ha più di due giorni, rosso quando non ha un dump utilizzabile |
| Blocco del designer | Chi detiene il blocco del designer, ambra quando è detenuto da più di 8 ore |
| Repository | Rosso quando un repository non è riuscito o non ha un working tree su disco |
| Seed di configurazione | Il file del [config seed](../seed/) è leggibile e si analizza, e il suo ultimo ricaricamento ha funzionato |
| Archivi di segreti | Ogni archivio di segreti risponde, ambra quando il token di un HashiCorp Vault scade entro 7 giorni |
| Runner | Ogni runner risponde e può eseguire job, ambra quando non ce n'è nessuno o non c'è un runner AnsibleForms predefinito |
| Espressioni server | Ambra quando [`EXPRESSION_SANITIZER`](../customization/security.html#env_EXPRESSION_SANITIZER) è `legacy` |
| Segreti | Ambra quando `ENCRYPTION_SECRET` è il valore predefinito pubblico o `ACCESS_TOKEN_SECRET` non è impostato |
| LDAP | I server di ogni directory LDAP abilitata sono raggiungibili, senza accedervi. Ambra quando uno di più server non risponde o un certificato TLS scade entro 14 giorni, rosso quando è scaduto |
| Archiviazione job | La dimensione delle tabelle dei job, ambra oltre 1 GB quando non è impostata nessuna conservazione dei job |
| Cartelle scrivibili | Ogni cartella configurata è scrivibile |
| Spazio su disco | Il disco che contiene i backup, ambra dall'85% di uso e rosso dal 95% |

Dalla 7.13.0 un repository, un archivio di segreti o un runner disattivato non viene controllato: lo indicano i dettagli della sua riga.

---

## Informazioni

Dati sull'istanza senza un verdetto, le prime cose che chiede una conversazione di supporto: la versione di AnsibleForms, l'URL di base, la versione e l'host del database, l'origine della configurazione, il config seed, le impostazioni di conservazione, i metodi di autenticazione, il server del [canale mail](../notification-channels.html) attivo, il livello e il percorso del log, l'uptime, il fuso orario, la versione di Node.js e la piattaforma.

La pagina legge `/api/v2/health`, che richiede un utente che ha effettuato l'accesso con `showSettings` o `showObservability`. Per un sistema di monitoraggio, usa invece le probe e le metriche di [Monitoraggio](../production/monitoring.html).
