---
layout: default
title: "Ruoli"
nav_order: 4
has_children: true
has_toc: false
redirect_from:
  - /config/roles.html
translated_from: 2cdda9447ad48e93cfc1ee81813f99b13d4ea1e4
---

# Ruoli
{: .no_toc }

Quali moduli vedono gli utenti, e cosa possono fare nell'app
{: .fs-6 .fw-300 }

---

Per gli admin: i ruoli dicono chi può accedere, quali moduli ogni utente vede ed esegue, e cos'altro può fare nell'app.

---

## Come funzionano i ruoli

Un ruolo indica utenti e gruppi, e tutti quelli che indica ricevono ciò che concede. Un modulo elenca nei suoi `roles` i ruoli che possono eseguirlo.

```yaml
controller_roles:
  - name: operators
    description: Run the daily forms
    groups:
      - local/operators          # chi riceve il ruolo
    options:
      allowJobRelaunch: true     # cosa gli permette di fare
```

| Domanda | Dov'è la risposta |
|---|---|
| Quali moduli vede un utente? | Quelli che elencano uno dei suoi ruoli, vedi [Moduli](../forms/) |
| Cos'altro può fare nell'app? | Le `options` del ruolo: [Opzioni dei ruoli](role-options.html) |
| E se un utente ha più ruoli? | Vede i moduli di tutti; un'opzione che uno di essi disattiva resta disattivata: [Come si combinano più ruoli](role-options.html#how-several-roles-combine) |
| E se nessun ruolo indica un utente? | Ha comunque il [ruolo `default`](roles/admin-and-default.html#the-default-role), come ogni utente che ha effettuato l'accesso |

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Chi riceve un ruolo](roles/members.html) | Indicare in un ruolo utenti e gruppi, locali o esterni |
| [I ruoli admin e default](roles/admin-and-default.html) | I due ruoli che ci sono sempre |
| [Campi di un ruolo](roles/fields.html) | Tutto ciò che un ruolo può contenere |
| [Opzioni dei ruoli](role-options.html) | Cosa permette un ruolo ai suoi membri, e come si combinano più ruoli |
| [Modificare i ruoli nell'app](roles/editing.html) | La pagina Ruoli, la sua procedura guidata, e chi può modificarli |
| [Dove sono conservati i ruoli](roles/files.html) | In un repository git, o in una cartella locale |
