---
layout: default
title: "Cosa vedono gli utenti"
parent: "Disclaimer"
nav_order: 1
translated_from: f0d26642fb81d856bdeb0bcbf1ecef246d679254
---

# Cosa vedono gli utenti
{: .no_toc }

La finestra di dialogo, quando ricompare, e cosa risponde l'API fino ad allora
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: cosa cambia un disclaimer abilitato per gli utenti e per gli script.

---

## La finestra di dialogo

Con una versione abilitata, ogni utente che accede la riceve in una finestra di dialogo prima di qualsiasi altra cosa, admin compresi:

1. Leggono il suo titolo e il suo testo.
2. Spuntano la casella, poi fanno clic su **Accetta**. **Rifiuta**, in rosso, invece li disconnette.

Dalla 7.3.0 la pagina dietro la finestra di dialogo resta sfocata finché non rispondono.

---

## Quando viene chiesto di nuovo agli utenti

Un utente accetta ogni versione una volta, quindi l'accesso successivo non chiede di nuovo. Queste azioni invece sì:

| Cosa fa un admin | A chi viene chiesto di nuovo |
|---|---|
| Abilita [un'altra versione](versions.html#enabling-a-version) | A ogni utente che non ha accettato quella versione |
| Salva un [testo modificato](versions.html#changing-the-text) con **Chiedi di nuovo a tutti** | A ogni utente |
| Usa [**Richiedi di nuovo**](acceptances.html#asking-users-again) su delle accettazioni | A quegli utenti |

Ricevono la finestra di dialogo alla pagina o azione successiva, senza accedere di nuovo.

---

## Cosa risponde l'API

Finché l'utente non accetta, l'API risponde alle chiamate della sua sessione con lo stato `403` e il codice `disclaimer_required`. Tre cose continuano a funzionare:

- `/api/v2/disclaimer`, per leggerlo, accettarlo o rifiutarlo.
- `/api/v2/profile`, il profilo dell'utente stesso.
- Gli eventi live che il browser segue.

A un [token API](../profile/api-token.html) non viene mai chiesto, perché uno script non ha nessuno che faccia clic.
