---
layout: default
title: Approvazioni
parent: Il tuo profilo
nav_order: 6
translated_from: ee21a50a3e8e328c74d2ed11236047ca0b9ab300
---

# Approvazioni
{: .no_toc }

Le tue approvazioni a un utente, gruppo o ruolo mentre sei via
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Cosa fa una delega

Dalla 7.12.0 una delega affida le tue approvazioni a qualcun altro per un periodo, per una vacanza per esempio. Va a uno dei tre:

- **Un utente**: quell'utente vota al tuo posto.
- **Un gruppo**: qualsiasi membro del gruppo vota al tuo posto.
- **Un ruolo**: chiunque abbia il ruolo vota al tuo posto.

Dal primo all'ultimo giorno, entrambi inclusi, nel fuso orario dell'app (**Impostazioni > Aspetto > Valori predefiniti**), il tuo delegato approva o rifiuta al tuo posto in ogni fase di approvazione che ti indica: tramite uno dei tuoi ruoli, uno dei tuoi gruppi o il tuo utente. Vedi [Delega](../forms/approval.html#delegation) nella pagina dell'approvazione.

- Un gruppo o un ruolo viene verificato al momento del voto: chi ne fa parte allora può votare al tuo posto.
- Conti una volta nel quorum della fase, chiunque voti per te.
- I voti del job dicono chi ha votato e per chi: `approved by john, for ldap/maria`.
- Tramite un gruppo o un ruolo dicono anche quale: `approved by john (ldap/DBAs), for ldap/maria`.
- Il tuo delegato non vota mai per te su un job che hai avviato tu, a meno che l'approvazione non imposti `allowSelf`.
- Il tuo delegato non può passare ad altri ciò che gli hai delegato, e una delega non ha effetto finché uno di voi è bloccato.
- I tuoi gruppi sono quelli del tuo ultimo accesso: un utente di directory che non ha mai effettuato l'accesso non ne ha ancora.

---

## La vista

Dalla 7.12.0 **Profilo > Approvazioni** ha due schede, ognuna una tabella con il suo conteggio accanto al nome:

- **Le mie deleghe** (`/profile/approvals`): le deleghe che hai dato, con **Delegato a**, il primo e l'ultimo giorno e un commento.
- **Delegate a me** (`/profile/approvals/to-me`): le deleghe che ti raggiungono, con **Delegato da**, in sola lettura.

**Delegate a me** elenca quelle date a te per nome, e quelle che ti raggiungono tramite uno dei tuoi gruppi o ruoli. La sua colonna **Delegato a** mostra quale. Ogni scheda ha la solita ricerca, **Colonne** ed **Esporta CSV** sulla riga del titolo.

---

## Una nuova delega

**Nuova delega**, sulla riga del titolo di **Le mie deleghe**, apre una finestra di dialogo. Il suo primo campo, **Delega a**, sceglie il tipo: **Utente**, **Gruppo** o **Ruolo**. Il campo sotto segue la scelta:

- **Utente**: `ldap/maria`. Chi approva al tuo posto, come tipo/nome; un nome semplice è locale.
- **Gruppo**: `ldap/DBAs`. Qualsiasi membro del gruppo può approvare al tuo posto.
- **Ruolo**: `dba`. Chiunque abbia il ruolo può approvare al tuo posto.

Mentre scrivi suggerisce i tuoi gruppi e ruoli, e tutti gli utenti, gruppi e ruoli quando puoi vederli nelle impostazioni. Un nome sconosciuto è comunque accettato, come un utente di directory che non ha ancora fatto l'accesso.

Poi **Inizio** e **Fine**, il primo e l'ultimo giorno, e un **Commento** facoltativo, per esempio il motivo.

- Una delega a se stessi, una che finisce prima di iniziare o una che si sovrappone a un'altra delle tue viene rifiutata.
- **Rimuovi delega**, nel menu di una riga, ne termina una.
- Una delega conservata in un repository mostra invece un lucchetto e si modifica nei suoi file.

---

## Chi può delegare

Ogni utente può farlo, a meno che uno dei suoi ruoli non disattivi l'opzione di ruolo `allowApprovalDelegation` (vedi [Opzioni di ruolo](../repositories/roles.html#role-options)). In quel caso la vista lo dice e non offre **Nuova delega**.

---

## Tutte le deleghe, nelle impostazioni

**Impostazioni > Accesso > Deleghe** elenca le deleghe di tutti gli utenti, per un admin, con l'icona di un utente, di un gruppo o di un ruolo davanti a ogni delegato. **Nuovo** e **Modifica** aprono la stessa finestra, anche con **Utente**. Una delega può anche venire da un repository con il tipo di utilizzo **Deleghe**, in un elenco `controller_approval_delegations:` (vedi [Configurazione in git](../repositories/config-as-code.html#approval-delegations)), o dalla sezione `approval_delegations:` del seed:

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

`delegate_type` è `user`, `group` o `role`, `user` se omesso, e dice cosa indica `delegate_to`.

Ogni voce è trovata dal suo utente e dal suo primo giorno.
