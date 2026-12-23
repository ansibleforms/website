---
layout: default
title: "Utenti locali"
parent: "Utenti e gruppi"
nav_order: 1
redirect_from:
  - /users-and-groups/several-groups.html
translated_from: 31fa39f025b29f151d306796cc7c86582222942f
---

# Utenti locali
{: .no_toc }

Aggiungere un utente, la sua pagina, e i suoi gruppi
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: gli utenti che accedono con una password conservata in AnsibleForms.

---

## Aggiungere un utente

**Aggiungi utente** apre la procedura guidata **Nuovo utente** in quattro passaggi:

| Passaggio | Cosa chiede |
|---|---|
| **Utente** | Il nome utente, la descrizione e l'email; solo il nome utente è obbligatorio |
| **Password** | La password, digitata due volte: **Avanti** attende finché le due non coincidono. Vedi le [regole per una password](../security/hardening.html#sign-in-limits-and-passwords) |
| **Gruppo** | Il gruppo locale a cui appartiene l'utente, e che gli dà i ruoli del gruppo |
| **Ruoli** | I ruoli dati all'utente stesso, ciascuno scelto con **Aggiungi ruolo**; nessuno è necessario |

Il passaggio **Ruoli** e la password digitata due volte sono novità della 7.8.0. **Salva**, all'ultimo passaggio, crea l'utente e poi gli dà i ruoli scelti: un ruolo che non è stato possibile dargli viene indicato in un messaggio, e l'utente viene creato comunque.

---

## La pagina di un utente

La pagina di un utente, `/settings/users/<id>`, ha queste schede:

| Scheda | Cosa mostra |
|---|---|
| **Dettagli** | L'interruttore **Consenti accesso**, il nome utente, la descrizione, l'email e, dalla 7.3.0, l'**Ultimo accesso** |
| **Gruppi** | I gruppi a cui appartiene l'utente |
| **Ruoli** | I ruoli che ha l'utente, e cosa concede ciascuno: **Direttamente**, **Tramite** un gruppo, o **Tutti**. **Aggiungi ruolo** ne dà uno all'utente stesso, **Rimuovi dal ruolo** glielo toglie |
| **Moduli** | I moduli che quei ruoli aprono |
| **Job** | I job avviati dall'utente, dal più recente |
| **Job salvati** | I valori dei moduli che l'utente ha salvato per eseguirli di nuovo |
| **Pianificazioni** | I job che l'utente ha pianificato con Esegui più tardi |
| **Attività** | Cosa ha registrato il registro di audit sulle azioni dell'utente |
| **Token API** | I token API dell'utente, con quando ognuno è stato creato, quando scade e quando è stato usato l'ultima volta; **Revoca** ne termina uno subito |

Dalla 7.3.0 gli accessi di un utente locale vengono registrati, come già quelli di un utente LDAP o SSO: **Ultimo accesso** mostra il più recente, e la lista degli utenti ha una colonna **Ultimo accesso** ordinabile per ogni origine, così un account che nessuno usa salta all'occhio. Un accesso rifiutato non viene registrato, e un utente locale che non ha effettuato l'accesso dall'aggiornamento mostra `–`.

**Cambia password** ed **Elimina** sono in alto a destra. Ciò che modifichi in **Dettagli**, compreso l'interruttore **Consenti accesso**, viene scritto da **Salva**. Il nome utente resta quello con cui l'utente è stato creato, e l'utente `admin` non si può mai eliminare.

---

## Più gruppi

Un utente locale può appartenere a più gruppi, e riceve i ruoli di ciascuno di essi: i ruoli indicano un gruppo come `local/<group>`.

Nella scheda **Gruppi**, **Aggiungi gruppo** aggiunge l'utente a un altro gruppo, e il menu di una riga o le caselle di spunta ne rimuovono uno. Un utente conserva almeno un gruppo. La lista degli utenti ha **Aggiungi a un gruppo** nel menu di ogni riga per fare lo stesso.
