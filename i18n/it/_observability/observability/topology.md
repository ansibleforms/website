---
layout: default
title: "Topologia"
nav_order: 4
translated_from: c6ec644e937714e068b3512b53e69d795f0d2cf7
---

# Topologia
{: .no_toc }

I nodi controller, i runner e i builder, e come è connesso ciascuno
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

## Il grafo

I nodi controller sono a sinistra, i builder a destra e i runner sotto di loro. La linea verso ciascuno è continua finché è connesso e tratteggiata quando non lo è. Il grafo si trascina, si ingrandisce e si apre a schermo intero. Si aggiorna ogni 10 secondi, e **Aggiorna** interroga di nuovo ogni runner. La casella di ricerca mantiene i runner e i builder la cui scheda contiene il testo, come un nome o uno stato.

---

## I dettagli di una scheda

Un clic su una scheda mostra ciò che se ne sa:

* Il suo stato, e il motivo quando non è connesso
* La sua versione, segnalata quando è più vecchia di quella del controller
* I job che esegue ora
* **Abilitato** per un runner o un builder, che lo attiva o disattiva subito; uno dichiarato nel [config seed](../seed/) si modifica lì
* **Testa connessione** e un pulsante verso la sua pagina, per un utente che può aprire quella pagina

Un runner o un builder in attesa di approvazione viene approvato o rifiutato lì, da un utente che può farlo.

---

## Aggiungere un runner o un builder

Un admin può aggiungere un runner da questa pagina, e un utente con l'opzione di ruolo `manageBuilders` un builder. Dalla 7.14.0 a quest'ultimo serve anche l'accesso alle impostazioni delle connessioni (`showConnectionsSettings`). Le finestre sono quelle di **Impostazioni > Connessioni**.
