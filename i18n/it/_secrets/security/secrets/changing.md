---
layout: default
title: "Cambiarlo"
parent: "Chiavi di cifratura"
nav_order: 2
translated_from: a7cd3875c1107a49754255c8ee082f2be4f34eb9
---

# Cambiarlo
{: .no_toc }

Impostarlo per la prima volta, o sostituirlo, senza perdere un segreto salvato
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: dalla 7.3.0 un nuovo `ENCRYPTION_SECRET` ricifra ogni segreto salvato all'avvio successivo. Nelle release precedenti, ogni segreto va inserito di nuovo.

---

## Come funziona

Lo fa il worker al suo avvio, prima che qualsiasi altra cosa scriva un segreto:

1. Scopre con quale chiave sono stati cifrati i segreti salvati: la nuova, la precedente o quella pubblica predefinita.
2. Decifra ogni segreto con quella chiave, e lo cifra con la nuova.
3. Li salva tutti insieme: se qualcosa non riesce, nulla viene cambiato e il server non si avvia.

Un'istanza senza `AF_ROLE` fa essa stessa da worker, quindi basta il suo riavvio.

---

## Cosa impostare

Dipende dalla chiave in uso finora:

| Finora | Cosa impostare |
|---|---|
| Nessun `ENCRYPTION_SECRET`, quindi la chiave pubblica predefinita | Solo `ENCRYPTION_SECRET`, con la nuova chiave |
| Una chiave tua | `ENCRYPTION_SECRET` con la nuova chiave, e [`ENCRYPTION_SECRET_PREVIOUS`](../../customization/security.html#env_ENCRYPTION_SECRET_PREVIOUS) con quella vecchia, per un solo avvio |

---

## Passo per passo

Per un solo server, con la vecchia chiave a portata di mano:

1. Fai un [backup](../../production/backups.html), e conserva la vecchia chiave nel tuo gestore di segreti: il backup si può leggere solo con quella.
2. Lascia finire i playbook in pausa. Ciò che hanno salvato non viene ricifrato, quindi non possono proseguire dopo un riavvio con la nuova chiave.
3. Imposta le variabili come sopra, per esempio:

   ```bash
   ENCRYPTION_SECRET=<the new key>
   ENCRYPTION_SECRET_PREVIOUS=<the old key>
   ```

4. Riavvia il server, e cerca questa riga nel suo log:

   ```
   [SECURITY] Re-encrypted 14 stored secrets from ENCRYPTION_SECRET_PREVIOUS with ENCRYPTION_SECRET
   ```

5. Rimuovi `ENCRYPTION_SECRET_PREVIOUS`, e riavvia ancora una volta.
6. Conserva la nuova chiave nel tuo gestore di segreti.

---

## Con più nodi

Un nodo del controller con la vecchia chiave non può leggere un segreto cifrato con la nuova, e se salva una credenziale la scriverebbe con la vecchia. Quindi cambiali tutti insieme:

1. Ferma i nodi del controller e il worker.
2. Imposta il nuovo `ENCRYPTION_SECRET` su tutti, ed `ENCRYPTION_SECRET_PREVIOUS` sul worker.
3. Avvia il worker, e attendi la riga nel suo log.
4. Avvia i nodi del controller.
5. Dai la nuova chiave a ogni [runner Node](../../rte/run.html) in modalità database che si registra da solo. A un runner in una modalità socket non serve nulla.

---

## Se la chiave è trapelata

Una nuova chiave protegge ciò che viene salvato da ora in poi, non ciò che è già stato copiato. Quando qualcuno potrebbe avere avuto sia la vecchia chiave sia il database o un backup, cambia anche le password e i token stessi, nei sistemi a cui appartengono.
