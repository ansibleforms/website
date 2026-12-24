---
layout: default
title: "Gestire le deleghe"
parent: "Approvazioni"
nav_order: 3
translated_from: b6a61579849e54a912aabcead639f8cedcee1329
---

# Gestire le deleghe
{: .no_toc }

Chi può delegare, e le deleghe di ogni utente
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: l'opzione di ruolo, l'elenco nelle Impostazioni, e le deleghe tenute nei file.

---

## Chi può delegare

Ogni utente può farlo, a meno che uno dei suoi ruoli non disattivi l'opzione di ruolo `allowApprovalDelegation` (vedi [Opzioni dei ruoli](../../repositories/role-options.html)). In quel caso la vista lo dice e non offre **Nuova delega**.

---

## Tutte le deleghe, nelle impostazioni

**Impostazioni > Accesso > Deleghe** elenca le deleghe di tutti gli utenti, per chi ha l'opzione di ruolo `showSettings` o, dalla 7.13.0, `showAccessSettings`, con l'icona di un utente, di un gruppo o di un ruolo davanti a ogni delegato. **Aggiungi delega** e **Modifica** aprono la stessa finestra, anche con **Utente**. Una delega può anche venire da un repository con il tipo di utilizzo **Deleghe**, in un elenco `controller_approval_delegations:` (vedi [Configurazione come codice](../../repositories/config-types.html#approval-delegations)), o dalla sezione `approval_delegations:` del config seed:

```yaml
controller_approval_delegations:
  - user: ldap/maria
    delegate_to: ldap/john
    start: 2026-12-24
    end: 2027-01-06
    comment: Christmas holidays

  - user: ldap/tom
    delegate_type: group
    delegate_to: ldap/DBAs
    start: 2027-02-01
    end: 2027-02-14
```

`delegate_type` è `user`, `group` o `role`, `user` se omesso, e dice cosa indica `delegate_to`. Ogni voce si individua con il suo utente e il primo giorno.
