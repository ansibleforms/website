---
layout: default
title: "Versioni"
parent: "Disclaimer"
nav_order: 2
translated_from: 66d7c98c1172f84b9672c6ce1d9c295b3d5338e7
---

# Versioni
{: .no_toc }

Aggiungere, abilitare, modificare ed eliminare una versione del disclaimer
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: ogni versione conserva un testo così come è stato accettato, quindi puoi sempre dire cosa ha accettato un utente.

---

## L'elenco delle versioni

Dalla 7.3.0 **Impostazioni > Accesso > Disclaimer** elenca le versioni, la più recente per prima:

| Colonna | Significato |
|---|---|
| **Abilitato** | Se questa è la versione che gli utenti accettano; al massimo una è abilitata |
| **Versione** | Il suo numero, contato a partire da 1 |
| **Titolo** | Il titolo della sua finestra di dialogo |
| **Pubblicata da** | Chi l'ha aggiunta |
| **Pubblicata** | Quando |
| **Accettazioni** | Quanti utenti l'hanno accettata |

Un clic su una riga, o **Modifica** nel menu della riga, apre la [pagina della versione](#a-versions-page). Il menu ha anche **Attiva** o **Disattiva**, ed **Elimina**.

---

## Aggiungere una versione

**Aggiungi avviso** apre una finestra di dialogo per una nuova versione, con il numero successivo, che non è abilitata finché non la abiliti tu:

| Campo | Significato |
|---|---|
| **Titolo** | Il titolo della finestra di dialogo, come Condizioni d'uso, al massimo 200 caratteri |
| **Testo** | Ciò che gli utenti accettano, al massimo 20000 caratteri. Testo semplice: gli a capo vengono mantenuti |
| **Casella** | Ciò che gli utenti spuntano prima di poter accettare, all'inizio "Ho letto e accetto queste condizioni.", al massimo 200 caratteri |

Tutti e tre sono obbligatori. La versione abilitata fino a quel momento resta quella che gli utenti accettano, quindi un nuovo testo si può preparare in anticipo.

---

## La pagina di una versione

Dalla 7.3.0 ogni versione ha una pagina propria, con due schede:

| Scheda | Cosa contiene |
|---|---|
| **Dettagli** | Il titolo, il testo, l'etichetta della casella e l'interruttore **Abilitato**, tutti scritti da **Salva** |
| **Accettazioni** | Chi ha accettato questa versione, vedi [Accettazioni](acceptances.html) |

**Anteprima** mostra la finestra di dialogo come la vedranno gli utenti, con le tue modifiche prima che vengano salvate. La casella di ricerca sopra le schede cerca in entrambe insieme: i campi in **Dettagli** e le righe in **Accettazioni**.

---

## Abilitare una versione

**Attiva** nel menu di una riga, o l'interruttore **Abilitato** nella pagina della versione, rende quella versione quella che gli utenti accettano e disattiva le altre.

Agli utenti che hanno già accettato quella versione non viene chiesto di nuovo, quindi si può riabilitare una versione precedente senza chiedere a tutti.

**Disattiva** sulla versione abilitata disattiva il disclaimer finché non si abilita di nuovo una versione; le versioni e le accettazioni restano.

---

## Cambiare il testo

**Salva** su un titolo, un testo o un'etichetta della casella modificati che gli utenti hanno già accettato chiede **Chiedere di nuovo a tutti?**:

| Risposta | Cosa succede |
|---|---|
| **Chiedi di nuovo a tutti** | Le accettazioni di questa versione vengono cancellate, e ogni utente la accetta di nuovo |
| **Mantieni come correzione** | Il testo viene riscritto, per esempio per un refuso, e le accettazioni continuano a valere: a nessuno viene chiesto di nuovo |

Una versione che nessuno ha ancora accettato viene salvata senza chiedere nulla.

Entrambe le risposte sostituiscono il testo che gli utenti hanno accettato. Quando devi conservarlo, insieme a chi l'ha accettato, [aggiungi una nuova versione](#adding-a-version) e abilita quella.

---

## Eliminare una versione

**Elimina**, nel menu della riga o nella pagina della versione, rimuove la versione **e la registrazione di chi l'ha accettata**. Eliminare la versione abilitata disattiva il disclaimer.

Per smettere di chiedere agli utenti ma conservare la registrazione, disabilita invece la versione.
