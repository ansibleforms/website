---
layout: default
title: "Aspetto"
nav_order: 2
redirect_from:
  - /appearance/defaults.html
  - /appearance/name.html
  - /appearance/logo.html
  - /appearance/icon.html
  - /appearance/links.html
  - /appearance/labels.html
  - /appearance/environment.html
permalink: /appearance.html
translated_from: 3fcf2a4084f5ac1b4f8cefcccd8b07225ca84afa
---

# Aspetto
{: .no_toc }

I valori predefiniti, il nome, il logo, l'icona del browser, i collegamenti dell'intestazione e le etichette accanto al logo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: dai all'istanza il tuo aspetto, in **Impostazioni > Aspetto**, con l'opzione di ruolo `showSettings`. Anche la sola opzione di ruolo `showAppearanceSettings` apre queste pagine, annunci compresi, senza il resto delle impostazioni.

Le pagine di questo gruppo sono **Valori predefiniti**, **Branding**, **Collegamenti**, **Etichette** e **Annunci**; gli annunci hanno una pagina tutta loro, [Annunci](announcements.html). Dalla 7.12.0 **Branding** contiene il nome, il logo e l'icona in tre schede, **Nome**, **Logo** e **Icona**; prima, ciascuno aveva una pagina propria. Un valore predefinito, un nome, un collegamento o un'etichetta salvati compaiono subito in tutti i browser aperti.

Queste impostazioni si possono tenere anche nel [config seed](seed/) o in un repository, come [Configurazione come codice](repositories/config-as-code.html). Un campo dichiarato dal seed è in sola lettura nella sua pagina.

---

## Valori predefiniti

**Valori predefiniti** imposta l'aspetto dell'app per un utente che non ha fatto una scelta propria nelle sue [preferenze](profile/preferences.html); la scelta dell'utente prevale sempre:

| Campo | Scelte | Senza una scelta |
|---|---|---|
| **Tema predefinito** | Segui il browser, Chiaro, Scuro o Colore, con uno di 12 colori per Colore | Segui il browser (Chiaro fino alla 7.2) |
| **Lingua predefinita** | Le lingue dell'app, salvata in [`DEFAULT_LANGUAGE`](customization/server.html#env_DEFAULT_LANGUAGE) | Inglese |
| **Vista dei moduli predefinita** | Riquadri o Elenco, per la pagina dei moduli | Riquadri |
| **Larghezza predefinita del menu** | Da 16 a 32 rem, per i menu a sinistra | 21 rem |
| **Fuso orario predefinito** | UTC, il browser di ogni utente o qualsiasi fuso per nome | UTC |
| **Formato data predefinito** | `YYYY-MM-DD`, `DD/MM/YYYY`, `MM/DD/YYYY` o `DD.MM.YYYY`, mostrati con la data di oggi | `YYYY-MM-DD` |

La lingua è una variabile d'ambiente e si applica senza riavvio. Con [`ALLOW_ENV_EDIT`](customization/configuration.html#env_ALLOW_ENV_EDIT) impostata a `0` la pagina la mostra in sola lettura.

La larghezza del menu vale per i menu a sinistra degli utenti che non ne hanno scelta una propria, trascinandone il bordo o nelle loro [preferenze](profile/preferences.html).

Dalla 7.11.0 la pagina è divisa nelle schede delle preferenze del profilo: prima **Tema**, poi le altre in ordine alfabetico del loro titolo nella lingua dell'utente, in italiano **Data e ora** (fuso orario e formato data, con un'anteprima dell'ora attuale), **Layout** (vista dei moduli e larghezza del menu) e **Lingua**. La sua casella di ricerca elenca le corrispondenze sotto il nome di ogni scheda.

### Seguire il browser

Dalla 7.3.0 **Segui il browser** mostra a ogni utente il tema chiaro o scuro richiesto dal suo browser, e cambia insieme a lui.

È il valore predefinito quando non si sceglie nessun tema predefinito, quindi una nuova installazione segue il browser. Passando il puntatore su uno dei colori di **Colore** si vede un'anteprima dell'app in quel colore; il tema che avevi ritorna quando il puntatore si sposta, e nulla viene salvato fino a **Salva**.

---

## Nome

**Branding > Nome** contiene il **Nome dell'applicazione**, mostrato nella scheda del browser e nella pagina di accesso. Se è vuoto, la scheda del browser mostra `AnsibleForms` e la pagina di accesso non mostra alcun nome.

---

## Logo

**Branding > Logo** sostituisce il logo di AnsibleForms nell'intestazione con la tua immagine, mostrata in ogni tema:

| Regola | Valore |
|---|---|
| Tipi | PNG, JPEG, WEBP, GIF e SVG |
| File più grande | 900 KB |
| Dimensione nell'intestazione | Al massimo 200 × 33 px, mantenendo le proporzioni |

Scegli un file, guardane l'anteprima in **Nuovo logo**, poi fai clic su **Carica**. **Logo attuale** mostra il logo in uso e la dimensione con cui lo mostra l'intestazione. **Rimuovi logo personalizzato** ripristina il logo predefinito, che segue il tema.

---

## Icona

**Branding > Icona** sostituisce l'icona di AnsibleForms nella scheda del browser e nei segnalibri:

| Regola | Valore |
|---|---|
| Tipi | PNG, ICO, SVG, WEBP, GIF e JPEG |
| File più grande | 256 KB |
| Risultato migliore | Un'immagine quadrata di almeno 64 × 64 px, oppure un SVG |

Scegli un file, guardane l'anteprima in **Nuova icona**, poi fai clic su **Carica**; **Rimuovi l'icona personalizzata** ripristina l'icona predefinita.

---

## Collegamenti

**Collegamenti** imposta i collegamenti dell'intestazione, per ogni utente che ha effettuato l'accesso, in due schede.

**Integrati** ha l'interruttore **Designer**, salvato in [`SHOW_DESIGNER`](customization/features.html#env_SHOW_DESIGNER) e applicato senza riavvio. Se è disattivato, il designer sparisce per tutti: il suo collegamento, la sua pagina e la sua API.

Dalla 7.14.0 ha anche l'interruttore **Osservabilità**, salvato in [`SHOW_OBSERVABILITY`](customization/features.html#env_SHOW_OBSERVABILITY), attivo per impostazione predefinita e applicato anch'esso senza riavvio. Se è disattivato:

- Le [pagine di osservabilità](observability/) spariscono per tutti, admin compresi, e i loro indirizzi non vengono trovati.
- Il [registro di audit](observability/audit-log.html) e il [log del server](production/logs.html) restano per chi può leggerli, e il collegamento nell'intestazione si chiama **Log**.
- Non viene aggiunto nulla alla cronologia che queste pagine conservano. Ciò che era conservato prima viene rimosso dopo 90 giorni.
- L'API continua a rispondere a chi ha l'opzione di ruolo.

**Personalizzati** contiene i tuoi collegamenti, come una wiki, un runbook o un portale di supporto. **Aggiungi collegamento** aggiunge una riga con questi campi:

| Campo | Significato |
|---|---|
| **Icona** | L'icona prima dell'etichetta, scelta da un elenco |
| **Etichetta** | Il testo del collegamento, al massimo 30 caratteri |
| **Indirizzo** | Un sito (`https://…`) o una pagina dell'app (`/forms/all`) |
| **Nuova scheda** | Apre il collegamento in una nuova scheda del browser |

I pulsanti di una riga la spostano: **→** mette il collegamento dentro quello sopra, che allora si apre come menu nell'intestazione, **←** lo riporta fuori nell'intestazione, e le frecce su e giù lo spostano (un menu insieme ai collegamenti che contiene). Un menu non ha bisogno di un indirizzo proprio.

L'intestazione contiene al massimo 5 dei tuoi collegamenti dopo quelli integrati, e al massimo 10 dentro ogni menu.

---

## Etichette

Le etichette accanto al logo dicono di quale istanza si tratta, come PRODUCTION o EU.

### L'elenco delle etichette

Dalla 7.3.0 **Impostazioni > Aspetto > Etichette** contiene più etichette accanto al logo dell'intestazione, come PRODUCTION ed EU:

| Colonna | Significato |
|---|---|
| **Abilitato** | Se l'etichetta compare accanto al logo e nella pagina di accesso |
| **Etichetta** | Il suo testo, mostrato come la pillola colorata che compare nell'intestazione |

Le righe seguono l'ordine dell'intestazione. Un clic su una riga, o **Modifica** nel menu della riga, apre la pagina dell'etichetta; il menu della riga ha anche **Abilita** o **Disabilita**, a seconda del caso, **Sposta su** e **Sposta giù** per cambiare l'ordine, ed **Elimina**.

L'intestazione e la pagina di accesso mostrano le etichette abilitate nel loro ordine. Oltre la terza, un **+N** grigio raccoglie le altre nel suo tooltip, e un telefono mostra la prima etichetta e il **+N**. Un'etichetta salvata compare subito in tutti i browser aperti.

### Aggiungere un'etichetta

**Aggiungi etichetta** apre una finestra di dialogo con i due campi dell'etichetta, entrambi obbligatori:

| Campo | Significato |
|---|---|
| **Etichetta** | Il testo dell'etichetta, come PRODUCTION, al massimo 40 caratteri |
| **Colore** | Blu, verde, ambra, arancione, rosso o grigio, come campioni rotondi; rosso all'inizio |

Un'anteprima mostra l'intestazione con tutte le etichette abilitate e quella nuova mentre la scrivi. Una nuova etichetta è abilitata e viene dopo le altre. La sua pagina ha una sola scheda, **Dettagli**, con gli stessi campi, il suo **Ordine** tra le etichette (prima il più basso), l'interruttore **Abilitato** e l'anteprima, tutti scritti da **Salva**.

### L'etichetta dell'ambiente della 7.2

Fino alla 7.2, **Impostazioni > Aspetto > Ambiente** impostava un'unica etichetta accanto al logo.

Con una sola etichetta, PRODUCTION EU e PRODUCTION US diventano entrambe PRODUCTION quando più istanze sono aperte una accanto all'altra. Dalla 7.3.0 l'aggiornamento rende quell'etichetta la prima della lista, con il suo testo, il suo colore e il fatto che comparisse o no, e fino alla 7.13 il vecchio indirizzo **Ambiente** apre la lista.

### Le etichette nel config seed

Dalla 7.3.0 il [config seed](seed/) dichiara le etichette nella sua sezione `labels`, ognuna con il suo testo e, se vuoi, il suo colore:

```yaml
labels:
  items:
    - name: PRODUCTION
      color: red
    - name: EU
      color: blue
      enabled: true
      position: 2
```

`color` è uno tra `blue`, `green`, `amber`, `orange`, `red` o `grey`, e `position` le ordina, dalla più bassa. Un'etichetta dichiarata nel seed è in sola lettura nella sua pagina, come ogni [oggetto gestito](seed/managed-objects.html).
