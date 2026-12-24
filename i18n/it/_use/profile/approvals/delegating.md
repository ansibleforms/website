---
layout: default
title: "Delegare le tue approvazioni"
parent: "Approvazioni"
nav_order: 2
translated_from: 167ffb453463f024205ddb945cf7cce6af2c0a27
---

# Delegare le tue approvazioni
{: .no_toc }

Far approvare qualcun altro per te mentre sei via
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per chiunque approvi job: cosa può fare un delegato, e come nominarne uno.

---

## Cosa fa una delega

Dalla 7.12.0 una delega affida le tue approvazioni a qualcun altro per un periodo, per una vacanza per esempio. Va a uno dei tre:

- **Un utente**: quell'utente vota al tuo posto.
- **Un gruppo**: qualsiasi membro del gruppo vota al tuo posto.
- **Un ruolo**: chiunque abbia il ruolo vota al tuo posto.

Dal primo all'ultimo giorno, entrambi inclusi, nel fuso orario dell'app (**Impostazioni > Aspetto > Valori predefiniti**), il tuo delegato approva o rifiuta al tuo posto in ogni fase di approvazione che ti indica: tramite uno dei tuoi ruoli, uno dei tuoi gruppi o il tuo utente. Vedi [Delega](../../forms/approval.html#delegation) nella pagina dell'approvazione.

- Un gruppo o un ruolo viene verificato al momento del voto: chi ne fa parte allora può votare al tuo posto.
- Conti una volta nel quorum della fase, chiunque voti per te.
- I voti del job dicono chi ha votato e per chi: `approved by john, for ldap/maria`.
- Tramite un gruppo o un ruolo dicono anche quale: `approved by john (ldap/DBAs), for ldap/maria`.
- Il tuo delegato non approva mai per te un job che hai avviato tu, a meno che l'approvazione non imposti `allowSelf`, ma può rifiutarlo.
- Il tuo delegato non può passare ad altri ciò che gli hai delegato, e una delega non ha effetto finché uno di voi è bloccato.
- La campanella e **Job > In attesa di approvazione** mostrano al tuo delegato i job che ti attendono. Un messaggio va comunque solo agli indirizzi e ai canali che il modulo nomina, quindi avvisa il tuo delegato, o usa un canale condiviso.
- Il tuo delegato può votare anche da Slack: lì il voto conta per te come nell'app.
- I gruppi sono quelli dell'ultimo accesso: un utente esterno (LDAP o SSO) che non ha mai effettuato l'accesso non ne ha ancora.

---

## La vista Approvazioni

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

Un ruolo si sceglie da un elenco di tutti i ruoli dell'app. Un utente o un gruppo si digita: vengono suggeriti i tuoi gruppi, e tutti gli utenti e i gruppi quando puoi vederli nelle Impostazioni. Un nome sconosciuto è comunque accettato, come un utente esterno (LDAP o SSO) che non ha ancora effettuato l'accesso.

Poi **Inizio** e **Fine**, il primo e l'ultimo giorno, e un **Commento** facoltativo, per esempio il motivo.

- Una delega a se stessi, una che finisce prima di iniziare o una che si sovrappone a un'altra delle tue viene rifiutata.
- **Rimuovi delega**, nel menu di una riga, ne termina una.
- Una delega conservata in un repository o nel config seed mostra invece un lucchetto, e si modifica lì.
- Una delega terminata non viene più elencata.
- Con l'[opzione di ruolo](../../repositories/role-options.html) `allowApprovalDelegation` disattivata non puoi delegare, e le deleghe che hai già creato non contano più.
