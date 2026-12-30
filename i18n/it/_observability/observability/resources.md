---
layout: default
title: "Risorse"
nav_order: 7
translated_from: 9c6d9a72b982f205e70143c3009dfb767ccd4318
---

# Risorse
{: .no_toc }

La CPU, la memoria, le richieste e lo spazio su disco che il server usa
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Dalla 7.14.0 le risorse sono quattro pagine, ognuna con l'uso attuale e una cronologia di 90 giorni. Nella 7.13 erano una sola pagina, con solo gli ultimi 10 minuti. Il [periodo, il grafico e la tabella](./#the-period) funzionano allo stesso modo in tutte.

---

## Calcolo

La CPU del server, misurata ogni 5 secondi. La cronologia la conserva per ora:

| Scheda | Cosa mostra |
|---|---|
| **CPU adesso** | Quanto dei suoi core usa ora il server, e la parte di AnsibleForms stesso. Il suo tooltip ha il thread principale, il carico e da quando AnsibleForms è in esecuzione |
| **CPU media** | La media del periodo |
| **CPU massima** | Il minuto più carico del periodo |
| **Tempo oltre il 90%** | Per quanto tempo la CPU è stata così carica |

Il thread principale risponde a ogni richiesta: quando è vicino al 100%, AnsibleForms è lento per quanti core siano liberi.

Nel grafico, la parte blu di una barra è la media e la parte grigia arriva fino al massimo. La tabella ha una riga per ogni ora, o per ogni nodo quando ce ne sono più di uno.

---

## Memoria

La memoria del server, misurata e conservata come la CPU. La cache dei file del sistema non conta come usata:

| Scheda | Cosa mostra |
|---|---|
| **Memoria adesso** | La memoria in uso, sul totale. Il suo tooltip ha la parte di AnsibleForms, il suo heap JavaScript e lo swap |
| **Memoria media** | La media del periodo |
| **Memoria massima** | Il minuto del periodo con più memoria in uso |
| **Quota AnsibleForms** | La parte della memoria del server che occupa AnsibleForms |

L'heap ha un proprio limite, e AnsibleForms si ferma quando è pieno. Il grafico e la tabella sono quelli di **Calcolo**.

---

## Rete

Le richieste HTTP che il server riceve e fa. Il database, LDAP e la mail via SMTP non sono HTTP, quindi non contano:

| Scheda | Cosa mostra |
|---|---|
| **Richieste in entrata** | Le richieste che AnsibleForms riceve, per esempio da un browser o da uno script, e quante al minuto ora |
| **Richieste in uscita** | Quelle che AnsibleForms fa, per esempio a un runner, a un archivio di segreti o a un canale di notifica |
| **Richieste fallite** | Quelle in entrata a cui il server ha risposto con un proprio errore (500 e oltre), e quelle in uscita rifiutate (400 e oltre) o senza risposta |
| **Risposta media** | Quanto ha impiegato il server a rispondere a una richiesta in entrata, e la più lenta |

La tabella ha una riga per ogni ora e percorso, o host per una richiesta in uscita, con le sue richieste, quelle fallite e il tempo medio. Gli id in un percorso compaiono come `:id`, e la query di un indirizzo non viene mai conservata. La tabella contiene le ultime 5000 righe del periodo.

---

## Archiviazione

Il disco della cartella dei dati, quello che contiene [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), e la dimensione di ogni cartella persistente:

| Scheda | Cosa mostra |
|---|---|
| **Spazio totale su disco** | La dimensione del disco |
| **Spazio usato** | Quanto ne è in uso, da qualsiasi cosa |
| **Spazio libero** | Quanto ne resta |
| **Tutte le cartelle** | Quanto occupano insieme le cartelle persistenti |

Il grafico mostra quanto era pieno il disco ogni giorno, e un clic su un giorno mostra le schede e le cartelle di quel giorno. Ogni scheda viene confrontata con l'ultimo giorno misurato prima.

La tabella ha una riga per ogni cartella, con la sua dimensione, la sua quota del disco, i suoi file e quando uno è cambiato l'ultima volta. Le cartelle vengono misurate di nuovo quando apri la pagina, al massimo ogni 5 minuti, e con **Aggiorna**.

---

## Cosa viene misurato

In un container con un proprio limite di CPU o di memoria, l'uso si misura rispetto a quel limite, e senza limite rispetto all'intera macchina. CPU, memoria e disco sono segnalati come **Alto** dall'85% e **Molto alto** dal 95%.

Con più nodi controller, ciò che si dice di adesso riguarda il nodo che risponde. La cronologia di **Calcolo**, **Memoria** e **Rete** ha tutti i nodi.
