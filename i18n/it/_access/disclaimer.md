---
layout: default
title: "Disclaimer"
nav_order: 2
has_children: true
has_toc: false
redirect_from:
  - /disclaimer/general.html
permalink: /disclaimer.html
translated_from: e29360765b7817d93acb2a390364ad265990e848
---

# Disclaimer
{: .no_toc }

Condizioni che ogni utente accetta una volta prima di usare l'app, registrate con chi ha accettato quale versione e quando
{: .fs-6 .fw-300 }

---

Per gli amministratori: chiedi a ogni utente di accettare delle condizioni d'uso, in **Impostazioni > Accesso > Disclaimer**, con l'opzione di ruolo `showSettings` o, dalla 7.13.0, `showAccessSettings`.

---

## Come funziona

Un disclaimer è un titolo, un testo e una casella da spuntare, conservati in versioni numerate:

1. [Aggiungi una versione](disclaimer/versions.html#adding-a-version) con il tuo testo. Nessuno la vede ancora.
2. La [abiliti](disclaimer/versions.html#enabling-a-version). È abilitata al massimo una versione: quella che gli utenti accettano.
3. Ogni utente la [accetta una volta](disclaimer/what-users-see.html), dopo l'accesso, e fino ad allora l'app non fa nient'altro per lui.
4. Ogni [accettazione](disclaimer/acceptances.html) viene registrata: chi, quale versione, quando e da dove.

Se nessuna versione è abilitata, a nessuno viene chiesto nulla.

---

## In questa sezione

Ogni argomento ha una pagina dedicata:

| Pagina | Cosa tratta |
|---|---|
| [Cosa vedono gli utenti](disclaimer/what-users-see.html) | La finestra di dialogo, quando ricompare, e cosa risponde l'API fino ad allora |
| [Versioni](disclaimer/versions.html) | Aggiungere, abilitare, modificare ed eliminare una versione |
| [Accettazioni](disclaimer/acceptances.html) | Chi ha accettato, e come chiederlo di nuovo ad alcuni utenti |
| [In git](disclaimer/in-git.html) | Tenere le versioni in un repository o nel seed |

Dalla 7.3.0 la pagina elenca ogni versione, e ogni versione ha una pagina propria. Fino alla 7.2 aveva invece tre schede (**Generale**, **Versioni** e **Accettazioni**); l'aggiornamento conserva ogni versione.
