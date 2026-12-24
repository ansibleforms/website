---
layout: default
title: "Campi di un ruolo"
parent: "Ruoli"
nav_order: 3
translated_from: 82c0140d333e5426a2644fe15d6fb04abe87c11a
---

# Campi di un ruolo
{: .no_toc }

Tutto ciò che un ruolo può contenere
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli admin che scrivono i ruoli a mano, o vogliono sapere cosa può limitare un ruolo.

---

## I campi

Ogni voce di `controller_roles:` ha questi campi; un ruolo indica almeno un gruppo o un utente, a parte il ruolo `default`.

| Campo | Cosa contiene |
|---|---|
| `name` | Il nome del ruolo, unico tra i ruoli; un modulo lo elenca nei suoi `roles` |
| `description` | A cosa serve il ruolo, mostrato nell'elenco dei ruoli |
| `groups` | I gruppi i cui membri ricevono il ruolo, ciascuno con il suo prefisso: `local/operators`, `ldap/Domain Admins` |
| `users` | Gli utenti che ricevono il ruolo, ciascuno con il suo prefisso: `local/jane`, `ldap/jdoe`, `entraid/jane@example.com` |
| `options` | Cosa possono fare gli utenti del ruolo, vedi [Opzioni dei ruoli](../role-options.html) |
| `credentials` | Le credenziali che gli utenti del ruolo possono usare, come espressioni regolari che corrispondono al nome intero (dalla 7.0.0) |
| `secretStores` | Gli archivi di segreti che gli utenti del ruolo possono leggere in linea, per nome (dalla 7.0.0) |
| `runners` | I runner su cui possono girare i job del ruolo, per nome (dalla 7.0.0) |

Il ruolo `default` accetta solo `name`, `description` e `options`, senza l'opzione `admin`: un gruppo, un utente o un limite al suo interno viene rifiutato.

---

## Limiti su credenziali, archivi di segreti e runner

Un utente nessuno dei cui ruoli elenca `credentials` può usare ogni credenziale. Appena uno dei suoi ruoli le elenca, può usare ciò che consente uno qualsiasi dei ruoli che le elencano, e il ruolo `admin` non è mai limitato; `__self__` è il database di AnsibleForms stesso. Un avvio che richiede una credenziale che i ruoli non consentono viene rifiutato prima che il job venga creato. Quando i ruoli elencano `credentials` ma nessun `secretStores`, anche un segreto letto in linea deve corrispondere a `credentials`, con il suo riferimento completo, come `vault:secret/myapp/.*`. `secretStores` e `runners` si combinano tra i ruoli allo stesso modo: `runners` limita il `runner` del modulo, o il runner predefinito quando non ne indica nessuno.
