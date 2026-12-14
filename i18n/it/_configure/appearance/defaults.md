---
layout: default
title: Valori predefiniti
parent: Aspetto
nav_order: 1
translated_from: 10ca7ddd084d519e1df311e9dad9d9a8943dda09
---

# Valori predefiniti
{: .no_toc }

Tema, lingua, date e larghezza del menu per chi non ne ha scelti
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## I valori predefiniti

**Valori predefiniti** imposta l'aspetto dell'app per un utente che non ha fatto una scelta propria nelle sue [preferenze](../profile/preferences.html); la scelta dell'utente prevale sempre:

| Campo | Scelte | Senza una scelta |
|---|---|---|
| **Tema predefinito** | Segui il browser, Chiaro, Scuro o Colore, con uno di 12 colori per Colore | Segui il browser (Chiaro fino alla 7.2) |
| **Lingua predefinita** | Le lingue dell'app, salvata in [`DEFAULT_LANGUAGE`](../customization/server.html#env_DEFAULT_LANGUAGE) | Inglese |
| **Vista dei moduli predefinita** | Riquadri o Elenco, per la pagina dei moduli | Riquadri |
| **Larghezza predefinita del menu** | Da 16 a 32 rem, per i menu a sinistra | 21 rem |
| **Fuso orario predefinito** | UTC, il browser di ogni utente o qualsiasi fuso per nome | UTC |
| **Formato data predefinito** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY`, mostrati con la data di oggi | `YYYY-MM-DD` |

La lingua è una variabile d'ambiente e si applica senza riavvio. Con [`ALLOW_ENV_EDIT`](../customization/configuration.html#env_ALLOW_ENV_EDIT) impostata a `0` la pagina la mostra in sola lettura.

La larghezza del menu vale per i menu a sinistra degli utenti che non ne hanno scelta una propria, trascinandone il bordo o nelle loro [preferenze](../profile/preferences.html).

Dalla 7.11.0 la pagina è divisa nelle schede delle preferenze del profilo: prima **Tema**, poi le altre in ordine alfabetico del loro titolo nella lingua dell'utente, in italiano **Data e ora** (fuso orario e formato data, con un'anteprima dell'ora attuale), **Layout** (vista dei moduli e larghezza del menu) e **Lingua**. La sua casella di ricerca elenca le corrispondenze sotto il nome di ogni scheda.

---

## Seguire il browser

Dalla 7.3.0 **Segui il browser** mostra a ogni utente il tema chiaro o scuro richiesto dal suo browser, e cambia insieme a lui.

È il valore predefinito quando non si sceglie nessun tema predefinito, quindi una nuova installazione segue il browser. Passando il puntatore su uno dei colori di **Colore** si vede un'anteprima dell'app in quel colore; il tema che avevi ritorna quando il puntatore si sposta, e nulla viene salvato fino a **Salva**.
