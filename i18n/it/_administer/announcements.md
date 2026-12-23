---
layout: default
title: "Annunci"
nav_order: 3
redirect_from:
  - /announcements/general.html
  - /announcements/list.html
  - /announcements/adding-one.html
permalink: /announcements.html
translated_from: 733d2819d52ad170352850b845826cf1c451ef28
---

# Annunci
{: .no_toc }

Messaggi sotto l'intestazione per tutti, come una finestra di manutenzione, ciascuno dal suo inizio alla sua fine
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: avvisa tutti gli utenti di una finestra di manutenzione o di un incidente, in **Impostazioni > Aspetto > Annunci**.

La pagina richiede l'opzione di ruolo `showSettings` o `showAppearanceSettings`. Dalla 7.3.0 è un'unica lista, e ogni annuncio ha la sua pagina e il suo interruttore Abilitato.

---

## Dove compaiono

Gli annunci compaiono come una riga sotto l'intestazione di ogni pagina, per ogni utente che ha effettuato l'accesso, ciascuno nel colore del suo tipo.

Più annunci abilitati possono comparire insieme, il più recente per primo. La pagina di accesso e un modulo incorporato in un altro sito non ne mostrano nessuno.

Ognuno ha un pulsante di chiusura. Un annuncio chiuso resta chiuso in quella scheda del browser finché la scheda non viene chiusa, o finché non cambiano il suo messaggio o la sua data di fine. Un annuncio salvato raggiunge subito tutti i browser aperti; uno che arriva alla sua data di inizio o di fine compare o scompare lì entro un minuto.

---

## Aggiungerne uno

**Aggiungi annuncio** apre una procedura guidata in due passaggi. **Messaggio** chiede cosa dice:

| Campo | Significato |
|---|---|
| **Messaggio** | Il testo, al massimo 500 caratteri. Obbligatorio. |
| **Tipo** | Il suo colore e la sua icona: blu per Info (il predefinito), ambra per Avviso, rosso per Pericolo |

**Quando** chiede quando compare:

| Campo | Significato |
|---|---|
| **Data di inizio** | Compare da questo momento. Lasciala vuota per mostrarlo subito. |
| **Data di fine** | In questo momento scompare e viene eliminato. Lasciala vuota per tenerlo finché non lo elimini. |

La data di fine deve essere successiva alla data di inizio e trovarsi nel futuro.

---

## La lista

**Impostazioni > Aspetto > Annunci** elenca ogni annuncio non ancora terminato, con queste colonne:

| Colonna | Significato |
|---|---|
| **Abilitato** | Se compare sotto l'intestazione dal suo inizio alla sua fine (dalla 7.3.0) |
| **Messaggio** | Il testo sotto l'intestazione |
| **Tipo** | Info, Avviso o Pericolo |
| **Data di inizio** | Quando inizia a comparire; `–` quando compare subito |
| **Data di fine** | Quando termina; `–` quando compare finché non viene eliminato |
| **Creato da** | Chi l'ha aggiunto |

Un clic su una riga, o **Modifica** nel menu della riga, apre la pagina dell'annuncio. Il menu ha anche **Abilita** o **Disabilita**, ed **Elimina**.

Una volta passata la sua data di fine, un annuncio viene eliminato: la lista conserva solo quelli in arrivo e quelli che stanno comparendo.

---

## La pagina di un annuncio

Dalla 7.3.0 ogni annuncio si apre in una pagina propria, in `/settings/announcements/<id>`, con una sola scheda, **Dettagli**.

Contiene il messaggio, il tipo, le date di inizio e di fine e l'interruttore **Abilitato**, tutti scritti da **Salva**. **Elimina** rimuove l'annuncio. Il titolo della pagina lo identifica con i primi caratteri del suo messaggio.

---

## Attivare o disattivare un annuncio

Dalla 7.3.0 ogni annuncio si attiva o si disattiva da solo, con il suo interruttore **Abilitato**.

Un nuovo annuncio è abilitato. **Disabilita** nel menu della sua riga lo nasconde subito sotto l'intestazione e lo lascia nella lista, e **Abilita** lo mostra di nuovo dalla sua data di inizio fino alla sua data di fine. L'interruttore **Abilitato** nella sua pagina fa lo stesso una volta salvato con **Salva**.

---

## Annunci come codice

Dalla 7.8.0 il [config seed](seed/) può dichiarare annunci nella sua sezione `announcements`, e un repository può contenerli per la [Configurazione come codice](repositories/config-as-code.html).

Lì un annuncio ha anche un nome, con cui viene trovato. Vedi [Etichette e annunci](repositories/config-types.html#labels-and-announcements) per il formato. Uno dichiarato nel seed resta modificabile nell'app, e l'applicazione successiva riscrive i valori del seed dove differiscono.

---

## L'interruttore Mostra annunci della 7.2

Fino alla 7.2, una scheda **Generale** aveva un interruttore **Mostra annunci** che li attivava o disattivava tutti insieme.

Dalla 7.3.0 quell'interruttore non c'è più. Se era disattivato, l'aggiornamento disabilita ogni annuncio, così nessuno inizia a comparire: abilita di nuovo quelli che vuoi.
