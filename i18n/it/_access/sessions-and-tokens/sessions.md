---
layout: default
title: "Sessioni del browser"
parent: "Sessioni e token"
nav_order: 1
translated_from: c4da245cc6b923a1ba29a82bced988d6fd87ff32
---

# Sessioni del browser
{: .no_toc }

Come resta attiva una sessione, quanto dura, e quando le arriva un nuovo ruolo
{: .fs-6 .fw-300 }

1. TOC
{:toc}

---

Per gli amministratori: cosa succede tra un accesso e una disconnessione.

---

## Come funziona una sessione

Un accesso, con una password o tramite single sign-on, dà al browser due token:

| Token | A cosa serve | Dura |
|---|---|---|
| Token di accesso | Inviato con ogni richiesta | `30m` per impostazione predefinita |
| Refresh token | Ottiene una nuova coppia di token una volta scaduto il token di accesso | `24h` per impostazione predefinita, e funziona una volta sola |

1. Il browser invia il suo token di accesso con ogni richiesta.
2. Una volta scaduto quel token, il browser chiede una nuova coppia con il suo refresh token, e invia di nuovo la richiesta. L'utente non si accorge di nulla.
3. Il nuovo refresh token dura di nuovo per tutto il suo tempo, quindi una sessione in uso non termina.
4. Un browser che resta inattivo più a lungo della durata del refresh token torna alla pagina di accesso.

I token sono conservati nel local storage del browser: tutte le schede condividono la sessione, e chiudere il browser non la termina. **Esci** sì.

---

## Quanto dura

Lo decidono due impostazioni. Una modifica salvata in **Impostazioni > Sistema > Sicurezza**, nella scheda **Token** (**Generale**, nella scheda **Autenticazione**, fino alla 7.13), si applica senza riavvio, ai token emessi da quel momento in poi:

| Impostazione | Predefinito | Cosa decide |
|---|---|---|
| [`ACCESS_TOKEN_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_EXPIRATION) | `30m` | Per quanto tempo si potrebbe usare un token di accesso intercettato, e quanto presto un nuovo ruolo arriva all'utente |
| [`ACCESS_TOKEN_REFRESH_EXPIRATION`](../customization/security.html#env_ACCESS_TOKEN_REFRESH_EXPIRATION) | `24h` | Per quanto tempo un browser inattivo resta connesso |

Scrivi l'unità insieme al numero: `15m`, `8h` o `7d`. Un numero da solo viene letto come millisecondi.

Per esempio, questo disconnette un browser dopo otto ore senza uso, così gli utenti accedono una volta per ogni giorno lavorativo:

```bash
ACCESS_TOKEN_EXPIRATION=15m
ACCESS_TOKEN_REFRESH_EXPIRATION=8h
```

Un refresh token viene comunque dimenticato dopo 30 giorni, dall'[attività di sistema](../jobs/system-tasks.html) **Rimuovi i token scaduti**. Un `ACCESS_TOKEN_REFRESH_EXPIRATION` più lungo mantiene quindi connesso un browser inattivo per 30 giorni al massimo.

---

## Quando le arriva un cambio di ruoli

I ruoli e le opzioni dei ruoli di una sessione vengono ricalcolati ogni volta che il browser ottiene una nuova coppia di token:

| Cosa è cambiato | Quando arriva a un utente connesso |
|---|---|
| Un ruolo, nell'app o in git | Alla nuova coppia successiva, quindi entro `ACCESS_TOKEN_EXPIRATION` |
| I gruppi di un utente locale | Lo stesso |
| I gruppi di un utente LDAP o SSO, nella sua directory o nel suo provider | Al suo accesso successivo, perché è allora che i gruppi vengono letti |

Un utente che non può aspettare si disconnette e accede di nuovo. Per togliere subito l'accesso, [termina le sue sessioni](ending.html).
