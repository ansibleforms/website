---
layout: default
title: "Rilancio e audit"
parent: "Assistente chat"
nav_order: 4
translated_from: fb24fe9417e868ce469a94f6e1fdf322c340b4b7
---

# Rilancio e audit
{: .no_toc }

Il rilancio dalla chat, il registro di audit e le limitazioni
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Rilancio

Una richiesta come "Esegui di nuovo il job 1234" (l'utente deve digitare l'ID del job, a meno che non sia stata la chat stessa ad avviarlo), per un job di un modulo che partecipa, mostra un'anteprima di un rilancio con le stesse regole di `relaunch_job` del server MCP, compresa la regola sulle password della [validazione all'avvio](../launch-validation), e mostra un riepilogo **Riavvia**; il pulsante lo avvia una volta. "Esegui di nuovo il job 1234 con il server web02" cambia solo quel campo.

---

## Audit

Ogni avvio dalla chat viene registrato come **chat.launch** con l'utente, il job, il modulo, il fornitore, l'hash del payload del riepilogo che è stato approvato e, per un rilancio, il job che esegue di nuovo. Le modifiche alle impostazioni della chat vengono registrate come qualsiasi altra modifica alle impostazioni.

---

## Limitazioni

L'assistente chat non fa ancora tutto ciò che fa un browser:

- Le password e i caricamenti di file non vengono compilati: un modulo che ne richiede si avvia dal browser.
- **I moduli wizard** partecipano solo dalla 7.4.1. Un passo facoltativo per cui l'utente non dà risposta viene saltato, e l'assistente lo dice.
- Le risposte arrivano in un unico blocco; lo streaming non è ancora supportato.
- Il modello può fraintendere una richiesta. La scheda di riepilogo mostra esattamente cosa verrà inviato; controllala prima di fare clic su **Avvia**.
