---
layout: default
title: "Modificare i ruoli nell'app"
parent: "Ruoli"
nav_order: 5
translated_from: 170073701a8428dd15a2deed7ea583d7c32f66e6
---

# Modificare i ruoli nell'app
{: .no_toc }

La pagina Ruoli, la sua procedura guidata, e chi può modificarli
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli admin: aggiungere e modificare ruoli senza toccare un file.

I ruoli si modificano in **Impostazioni > Accesso > Ruoli**, e un salvataggio li riscrive dove vengono letti.

---

## Aggiungere un ruolo

**Aggiungi ruolo** apre la procedura guidata **Nuovo ruolo**, in quattro passaggi dalla 7.8.0:

| Passaggio | Cosa chiede |
|---|---|
| **Dettagli** | Il nome, unico tra i ruoli, e la descrizione. **Avanti** attende un nome che nessun altro ruolo abbia |
| **Permessi** | Le [opzioni dei ruoli](../role-options.html), nei loro cinque gruppi, partendo dai valori predefiniti di tutti |
| **Utenti** | Gli utenti che il ruolo indica, ciascuno scelto con **Aggiungi utente** |
| **Gruppi** | I gruppi che il ruolo indica, ciascuno scelto con **Aggiungi gruppo** |

**Salva**, all'ultimo passaggio, aggiunge il ruolo e salva i ruoli; se il salvataggio viene rifiutato, la procedura guidata resta aperta e non viene aggiunto nulla. Una riga dell'elenco apre la pagina del ruolo, con le schede **Dettagli** (nome, descrizione e permessi), **Utenti**, **Gruppi** e **Moduli**. **Dettagli** viene scritta da **Salva**; l'aggiunta o la rimozione di un utente o di un gruppo viene salvata subito. **Aggiungi ruolo** è disattivato finché i ruoli non possono essere salvati dalla pagina, ad esempio quando provengono da un template ytt.

---

## Chi può modificarli

Un utente con l'opzione di ruolo `showSettings` modifica i ruoli; con la sola `showAccessSettings`, dalla 7.13.0, sono in sola lettura. Solo un amministratore cambia chi è amministratore, tramite il ruolo `admin` o un ruolo con l'opzione `admin`, o toglie un'opzione agli amministratori. Nessun salvataggio può togliere l'amministrazione, l'accesso (`allowLogin`) o le impostazioni (`showSettings`) all'amministratore che salva. Un salvataggio viene rifiutato finché qualcuno tiene il [blocco del designer](../../designer/lock.html).

---

## Con un repository

Con un repository per i ruoli, un salvataggio scrive solo i ruoli che ha cambiato, ciascuno nel suo file, mantenendo i commenti e le altre voci, e la modifica attende il **Push** del repository. Viene rifiutato finché il repository non è clonato, finché i suoi ruoli sono un template ytt, o finché git contiene un ruolo che l'app rifiuta: correggilo prima in git.
