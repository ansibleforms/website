---
layout: default
title: Approvazioni
parent: Il tuo profilo
nav_order: 6
translated_from: 6f23763aa676f77549aa2eff602909b856ad7196
---

# Approvazioni
{: .no_toc }

Affida le tue approvazioni a un altro utente durante la tua assenza
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cosa fa una delega

Dalla 7.12.0 una delega affida le tue approvazioni a un altro utente per un periodo, per esempio per le ferie.

Dal primo all'ultimo giorno, entrambi inclusi, nel fuso orario dell'app (**Impostazioni > Aspetto > Valori predefiniti**), il tuo delegato approva o rifiuta al tuo posto in ogni fase di approvazione che ti indica: tramite uno dei tuoi ruoli, uno dei tuoi gruppi o il tuo utente. I voti del job dicono chi ha votato e per chi, `approved by john, for ldap/maria`, e tu conti una volta nel quorum della fase, chiunque voti. Vedi [Delega](../forms/approval.html#delegation) nella pagina dell'approvazione.

- Il tuo delegato non vota mai per te su un job che hai avviato tu, a meno che l'approvazione non imposti `allowSelf`.
- Il tuo delegato non può passare ad altri ciò che gli hai delegato, e una delega non ha effetto finché uno di voi è bloccato.
- I tuoi gruppi sono quelli del tuo ultimo accesso: un utente di directory che non ha mai effettuato l'accesso non ne ha ancora.

---

## Le tue deleghe

**Profilo > Approvazioni** elenca le tue deleghe, con l'utente, il primo e l'ultimo giorno e un commento. **Nuova delega**, sulla riga del titolo, apre una finestra di dialogo:

| Campo | Cosa accetta |
|---|---|
| **Delega a** | L'utente, come `<type>/<username>`: `ldap/john`, `entraid/anna`, o un nome semplice per un utente locale |
| **Inizio**, **Fine** | Il primo e l'ultimo giorno |
| **Commento** | Facoltativo, ad esempio il motivo |

Una delega a se stessi, una che finisce prima di iniziare o una che si sovrappone a un'altra delle tue viene rifiutata. **Rimuovi delega**, nel menu di una riga, ne termina una. Una delega conservata in un repository mostra invece un lucchetto e si modifica nei suoi file.

Sotto, **Delegate a me** elenca le deleghe che altri ti hanno dato, in sola lettura.

---

## Chi può delegare

Ogni utente può farlo, a meno che uno dei suoi ruoli non disattivi l'opzione di ruolo `allowApprovalDelegation` (vedi [Opzioni di ruolo](../repositories/roles.html#role-options)). In quel caso la vista lo dice e non offre **Nuova delega**.

---

## Tutte le deleghe, nelle impostazioni

**Impostazioni > Accesso > Deleghe** elenca le deleghe di tutti gli utenti, per un admin. **Nuovo** e **Modifica** aprono la stessa finestra, anche con **Utente**. Una delega può anche venire da un repository con il tipo di utilizzo **Deleghe**, in un elenco `controller_approval_delegations:` (vedi [Configurazione in git](../repositories/config-as-code.html#approval-delegations)), o dalla sezione `approval_delegations:` del seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays
```

Ogni voce è trovata dal suo utente e dal suo primo giorno.
