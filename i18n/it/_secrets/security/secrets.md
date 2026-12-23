---
layout: default
title: "Chiavi di cifratura"
nav_order: 4
has_children: true
has_toc: false
translated_from: 46e0b6ec365155cbfb80583e0e825c6fc50ba93f
---

# Chiavi di cifratura
{: .no_toc }

I due segreti principali, cosa proteggono, e come cambiarli
{: .fs-6 .fw-300 }

---

Per gli amministratori: le chiavi di cui ha bisogno AnsibleForms stesso. I segreti con cui accede ad altri sistemi sono [credenziali](../credentials.html), e come un segreto vi arriva è descritto in [Segreti dall'ambiente](../secrets-from-the-environment.html).

---

## I due segreti principali

Due segreti proteggono tutto il resto, e ognuno ha un compito proprio:

| Segreto | Cosa protegge | Se non è impostato | Se cambia |
|---|---|---|---|
| [`ENCRYPTION_SECRET`](../customization/security.html#env_ENCRYPTION_SECRET) | Le password e i token salvati nel database | Si usa una chiave predefinita, pubblica nel codice sorgente | I segreti salvati vengono [ricifrati](secrets/changing.html), quando dai anche la vecchia chiave |
| [`ACCESS_TOKEN_SECRET`](../customization/security.html#env_ACCESS_TOKEN_SECRET) | Le sessioni e i token API | A ogni avvio viene creata una chiave casuale, quindi ogni riavvio disconnette tutti | Ogni sessione e ogni token API termina |

Impostali entrambi prima che l'istanza contenga dati reali:

1. Crea due valori casuali diversi, uno per ciascuno.
2. Mettili nell'ambiente del server, mai in un file di cui fai il commit.
3. Conserva una copia di entrambi nel tuo gestore di segreti: AnsibleForms non li mostra mai, e li lascia fuori dai suoi backup.

Finché ne manca uno, ogni avvio registra un avviso `[SECURITY]`, e il controllo **Segreti** del [Monitoraggio](../production/monitoring.html) è ambra.

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Il segreto di cifratura](secrets/encryption-secret.html) | Cosa cifra, come crearne uno buono, e quali server ne hanno bisogno |
| [Cambiarlo](secrets/changing.html) | Impostarlo per la prima volta, o sostituirlo, senza perdere un segreto salvato |
| [Backup e una chiave persa](secrets/backups-and-loss.html) | Ripristinare su un altro host, o ripartire senza la vecchia chiave |
| [Risoluzione dei problemi](secrets/troubleshooting.html) | I messaggi all'avvio, e cosa fare |
| [La chiave di firma](../sessions-and-tokens/signing-key.html) | `ACCESS_TOKEN_SECRET`, nella sezione Sessioni e token |
