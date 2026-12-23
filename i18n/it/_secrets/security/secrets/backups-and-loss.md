---
layout: default
title: "Backup e una chiave persa"
parent: "Chiavi di cifratura"
nav_order: 3
translated_from: 4c5560ee1fa13372ed6f357101c4e3fcb592e37f
---

# Backup e una chiave persa
{: .no_toc }

Ripristinare su un altro host, o ripartire senza la vecchia chiave
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: un backup contiene i segreti salvati cifrati, e mai la chiave di cui hanno bisogno.

---

## Di cosa ha bisogno un backup

Un backup omette di proposito `ENCRYPTION_SECRET`, `ENCRYPTION_SECRET_PREVIOUS` e `ACCESS_TOKEN_SECRET`: chi trova il backup non può leggere i segreti che contiene. Conserva con ogni backup, in un altro posto, la chiave in uso quando è stato fatto. Vedi [Backup](../../production/backups.html).

---

## Ripristinarlo

Cosa impostare dipende dalla chiave del server su cui ripristini:

| Il server ha | Cosa fare |
|---|---|
| La chiave con cui è stato fatto il backup | Nient'altro: ripristinalo |
| Un'altra chiave, come un nuovo host o una chiave cambiata nel frattempo | Ripristinalo, imposta `ENCRYPTION_SECRET_PREVIOUS` sulla chiave del backup e riavvia: i segreti ripristinati vengono [ricifrati](changing.html) con la chiave del server |

Fino a quel riavvio, tutto ciò che usa un segreto salvato non riesce ad accedere.

---

## Quando la chiave è persa

Nulla può recuperare i segreti salvati: né AnsibleForms, né un backup. Cerca prima dove potrebbe essercene una copia:

- Il `Secret` nel cluster. Quello generato dal chart Helm sopravvive a `helm uninstall`.
- Il file d'ambiente dell'app, e i backup di quell'host.
- Un container ancora in esecuzione, o uno fermo: `docker inspect <container>` mostra le sue variabili.

Senza la chiave il server rifiuta di avviarsi, perché non può leggere ciò che è salvato. Per proseguire senza i vecchi segreti:

1. Ferma il server, e fai una copia del database.
2. Imposta un nuovo `ENCRYPTION_SECRET`, e questa volta conservane una copia.
3. Rimuovi dal database il contrassegno della vecchia chiave:

   ```sql
   UPDATE AnsibleForms.settings SET encryption_check = NULL;
   ```

4. Avvia il server. I segreti salvati ci sono ancora, ma sono illeggibili.
5. Inserisci di nuovo ogni segreto: le credenziali, gli indirizzi dei webhook, e la chiave API dell'assistente chat quando non è una credenziale.

{: .warning }
> Fallo solo quando la chiave è davvero persa. Se la ritrovi più tardi, con essa si può leggere ancora solo la copia del database del passo 1.

Gli utenti locali accedono come prima. I segreti tenuti nel [config seed](../../seed/) tornano all'avvio, e quelli di un [repository](../../repositories/config-as-code.html) con il suo prossimo pull.
