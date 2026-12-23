---
layout: default
title: "Accettazioni"
parent: "Disclaimer"
nav_order: 3
translated_from: c8ca42236e07cd774ab8dac1b6a3ba7ff0a95969
---

# Accettazioni
{: .no_toc }

Chi ha accettato quale versione, e come chiederlo di nuovo ad alcuni utenti
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: la registrazione della risposta di ogni utente, per un audit o per chiedere di nuovo.

---

## Chi ha accettato

La scheda **Accettazioni** della [pagina di una versione](versions.html#a-versions-page) le elenca, le più recenti per prime:

| Colonna | Significato |
|---|---|
| **Utente** | Il nome utente |
| **Accesso** | Come ha effettuato l'accesso: Locale, LDAP, Microsoft Entra ID o OpenID Connect |
| **Accettato** | Quando |
| **Indirizzo IP** | Da dove |
| **Browser** | Il suo browser |

L'elenco si può esportare, come ogni tabella. Dietro un reverse proxy, imposta `TRUST_PROXY` così che l'indirizzo sia quello dell'utente e non quello del proxy: vedi [Indirizzi dei client](../production/reverse-proxy.html#client-addresses).

---

## Chiedere di nuovo agli utenti

Dalla 7.3.0 si può chiedere a utenti scelti di accettare di nuovo una versione, senza chiederlo a tutti:

1. Apri la versione, e la sua scheda **Accettazioni**.
2. Usa **Richiedi di nuovo** nel menu della riga di un utente, oppure spunta più righe e usa **Richiedi di nuovo** sopra l'elenco.
3. Conferma.

Le loro accettazioni vengono cancellate, e gli utenti ricevono il disclaimer alla pagina o azione successiva, senza accedere di nuovo.

---

## Nel registro di audit

Il [registro di audit](../production/logs.html#audit-trail) registra anche ogni accettazione, ogni rifiuto e ogni modifica del disclaimer. Un rifiuto compare lì, non nella scheda **Accettazioni**.
