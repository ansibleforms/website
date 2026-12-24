---
layout: default
title: "Risorse"
nav_order: 4
translated_from: ad74fca748b99897dac1115aa617bda76a16b406
---

# Risorse
{: .no_toc }

CPU, memoria e disco usati dal server
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Le schede

Il server si misura ogni 5 secondi, e la pagina lo segue:

| Scheda | Cosa mostra |
|---|---|
| **CPU** | Quanto dei suoi core usa il server, ora e negli ultimi 10 minuti |
| **Memoria** | La memoria in uso, ora e negli ultimi 10 minuti; la cache dei file del sistema non conta |
| **Disco** | Quanto è pieno il disco della cartella dei dati, quello che contiene [`BACKUP_PATH`](../customization/paths.html#env_BACKUP_PATH), e quanto è libero |

Una scheda è segnalata come **Alto** dall'85% e **Molto alto** dal 95%.

---

## Cosa viene misurato

In un container con un proprio limite di CPU o di memoria, l'uso si misura rispetto a quel limite, e senza limite rispetto all'intera macchina. Con più nodi controller, la pagina mostra il nodo che risponde.
